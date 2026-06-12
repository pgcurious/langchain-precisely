# Chapter 7 — Tools and Agents

> "The agent never does anything. It only ever suggests. The doing is yours — and so, therefore, is the responsibility."

## Tools: the model proposes, the program disposes

Chapter 2 established that a model has no side effects: it emits tokens, nothing else. Yet "AI agents" book meetings and query databases. The mechanism must therefore be — there is no alternative — ordinary code that *reads the model's output and acts on it*. Let us define the contract precisely.

**Definition.** A *tool* is a function with (1) a typed signature, (2) a natural-language description, and (3) an implementation. The model is shown only (1) and (2); when it wants the tool used, it emits a structured request — *this tool, these arguments* — and **your program** validates the request, executes (3), and feeds the result back as a message.

```python
from langchain_core.tools import tool

@tool
def get_account_balance(account_id: str) -> str:
    """Return the current balance for a customer account.
    Use ONLY when the customer asks about their own balance."""
    return bank_api.balance(account_id)

model_with_tools = model.bind_tools([get_account_balance])
ai_msg = model_with_tools.invoke("What's the balance on ACC-1042?")
ai_msg.tool_calls   # → [{"name": "get_account_balance", "args": {"account_id": "ACC-1042"}, ...}]
```

Note what `invoke` returned: not a balance — a *request*. Nothing has touched the bank API yet. The model proposed; nothing has disposed. And notice where the docstring went: to the model, verbatim. **A tool's description is a specification read by a nondeterministic interpreter** — every Chapter 3 discipline applies. A vague description ("gets data") begets misuse; the boundary line "use ONLY when…" is an invariant stated at the one point the model can read it. Most "agent picked the wrong tool" bugs are, on inspection, description bugs — spec bugs, in the human's handwriting.

## The agent, defined honestly

Who executes the tool call and decides what happens next? In a chain (Chapter 4), control flow was fixed at construction time — that was a chain's *definition*. To let the model's output determine the next step is to cross that definitional boundary, and the thing on the other side deserves a precise name:

**Definition.** An *agent* is a state machine in which the **transition function is computed by an LLM**. The state is the message history; at each step the model reads the state and selects the next action — call a tool (and which, with what arguments) or stop and answer.

Written as Chapter 1 demands:

```
state      = ⟨messages⟩
transition = a := M(messages)                       — the model CHOOSES
             if a is tool_call(t, args):
                 r := execute(t, args)               — your code acts
                 messages := messages + ⟨a, ToolMsg(r)⟩   — loop
             if a is answer:
                 messages := messages + ⟨a⟩; HALT
```

This loop — reason, act, observe, repeat — is the ReAct pattern, and seeing it as a state machine instantly surfaces what the word "agent" hides. A chain was nondeterministic only in its *values* (what text comes out). An agent is nondeterministic in its **control flow**: which path, how many iterations, whether it halts. Every guarantee Chapter 4's fixed algebra gave us — verifiable seams, predictable cost, structural termination — is surrendered, by definition, the moment the route belongs to the model. Sometimes that trade is right: when the path genuinely cannot be known in advance (which tools, in which order, depending on what each reveals). The professional sin is not making the trade — it is making it *without noticing the price*, reaching for an agent where a chain would do. "Could this be a chain?" is the first question of every agent design review, and the answer is yes more often than the demo culture admits.

## Safety and liveness, now with teeth

Chapter 1 planted the distinction; an agent is where it flowers, because both halves now fail in new ways.

**Liveness — "something good eventually happens."** Does the loop halt? In a chain, termination was structural (a finite pipeline ends). In an agent, halting is a *decision the model makes* — so nothing guarantees it. Real agents loop: search again, get similar results, search again. Lamport taught the field that you cannot wish liveness into a system; you must *enforce* it. And since we cannot prove the model will stop, we do what Chapter 2's generation loop did at small scale: **impose a bound**. Recursion limits and step budgets are not configuration trivia — they are the system's only honest liveness guarantee, the engineering confession that the transition function is beyond proof.

**Safety — "nothing bad ever happens."** The model chooses transitions, and some transitions must never be chosen: refunds above a threshold, deletions, payments. A prompt saying "be careful" is a *request*, executed by Chapter 3's unreliable interpreter. Safety invariants must live where the model cannot out-talk them — **in the executing code**: validate arguments before execution, gate irreversible tools on human approval, give the agent's credentials the minimum scope so that a catastrophic call *fails at the permission layer* even if every other layer waves it through. The cheap way to think about it: treat the model's output as you would treat user input in a web app — attacker-grade, always validated, never trusted with the keys. (Chapter 9 sharpens this: via prompt injection, the model's output can be *steered by* attacker input, so this is not even a metaphor.)

In LangChain, the loop comes prebuilt — note how every term answers to the spec above:

```python
from langgraph.prebuilt import create_react_agent

agent = create_react_agent(
    model, tools=[get_account_balance, initiate_refund],
    prompt="You are a support agent. Never initiate refunds over $100 "
           "without escalating to a human.",
)
agent.invoke({"messages": [("human", "Refund my duplicate charge of $40")]},
             {"recursion_limit": 25})        # the liveness bound, explicit
```

And read that prompt with Chapter 3's eyes: the $100 rule is *in the prompt*, i.e., requested-not-ensured. The honest version also enforces it inside `initiate_refund` itself. If the rule lives only in the prompt, the system's real specification is "the model will probably comply" — words no architect should be able to type with a straight face. As a one-sentence summary of agent engineering: **the model is the strategist; the tools are the law.**

## One unreliable node

Lamport's joke defined a distributed system as one where a computer you didn't know existed can ruin your day. An agent is its inversion — a distributed system of *one* node, where the node is unreliable in a way no datacenter machine ever was: it fails not by crashing (detectable, retryable) but by **confidently doing a plausible wrong thing** — Byzantine failure, in the technical sense: arbitrary behavior that does not announce itself as failure. The distributed-systems playbook for Byzantine components transfers almost without translation, and it is the agent-engineering playbook: never grant an unverified component irreversible authority; cross-check critical outputs (Chapter 9's evaluation, the Vedic reciters of Chapter 5); bound every loop; log every step (observability — the agent's message history is its own audit log, one of the few mercies of the design).

## What we now know precisely

- A tool = typed signature + NL description + implementation; the model sees only the first two and emits *requests*. The description is a spec — Chapter 3 applies in full.
- An agent = a state machine whose transition function is an LLM. The definitional boundary with chains is who owns control flow.
- Liveness must be imposed (step bounds), not hoped for; safety must live in the executing code and the permission layer, not in the prompt.
- An agent is a one-node Byzantine system; the distributed-systems trust playbook transfers directly.

## Think Before You Code

1. Pencil only: design the tool set for an agent that manages your calendar. For each tool, write the one-sentence description *as a specification* — then attack your own descriptions: find an instruction a model could plausibly misread. Fix it. (This adversarial pass against your own spec is the chapter, compressed.)
2. Your agent must "reschedule all meetings when a flight is delayed." Classify every property you care about as safety or liveness. Now mark where each is enforced: prompt, code, or permission layer. Any property enforced only in the prompt — justify that to an auditor, in writing.
3. A chain re-runs after a crash and re-sends one email; annoying. An agent re-runs after a crash mid-loop and re-executes a `transfer_funds` tool call. Name the classical distributed-systems property the tool was missing, and sketch the fix. (Hint: the answer is older than you are.)

---

[← Chapter 6](06-rag.md) · [Next: Chapter 8 — LangGraph: The State Machine Made Explicit →](08-langgraph.md)
