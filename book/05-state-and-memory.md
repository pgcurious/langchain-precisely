# Chapter 5 — State and Memory

> "A distributed system is one in which the failure of a computer you didn't even know existed can render your own computer unusable."
> — Leslie Lamport

## The illusion, dismantled

Chapter 2 established a fact that most chatbot users would refuse to believe: **the model remembers nothing.** Each call is the model's first day on Earth. Yet every chatbot appears to remember. Time to dismantle the trick, with the three questions from Chapter 1.

**What are the states?** A conversation's state is simply the message history:

```
state = ⟨m₁, m₂, ..., mₙ⟩        — a sequence of messages with roles
```

**What are the transitions?** One conversational turn is one transition:

```
on user input u:
    history := history + ⟨Human(u)⟩
    a := M(history)                  — the stateless model, given EVERYTHING
    history := history + ⟨AI(a)⟩
```

That is the entire secret. The model is called with the *whole history every time*. "Memory" is not in the model; it is a state variable held by your program, replayed into the stateless function on every turn. The chatbot does not remember you. It *rereads* you.

**Definition.** *Memory*, in an LLM application, is (1) a state variable holding conversation history, plus (2) a policy deciding what part of it to replay into the model on each call.

Part (2) is where engineering lives, because of an unforgiving constraint: the model's input window is finite, and every replayed token costs money and latency. Memory is therefore not a storage problem. **It is a lossy-compression problem**: which past is worth paying to rereread?

## The forgetting policies

Three canonical policies, with their precise tradeoffs — each is a different answer to "what do we discard?"

**1. Keep everything.** Perfect fidelity; cost grows linearly with conversation length; dies at the context limit. Correct for short interactions, indefensible for long-running ones.

**2. Sliding window — keep the last k messages.** Constant cost; perfect *recent* fidelity; total amnesia beyond the horizon. The failure mode is signature: "As I told you at the start, I'm calling about my mother's account—" and the model, its window having slid past the start, cheerfully asks who the caller is.

**3. Summarization — compress the old, keep the recent verbatim.** State becomes `(summary, recent_messages)`; on overflow, fold the oldest messages *into* the summary using the model itself. Cost is bounded; old information survives — but as the model's *paraphrase* of it. You have introduced a second nondeterministic process whose errors are silent and compounding: a summary of a summary of a summary drifts, like a rumor.

There is a fourth policy — store everything externally and *retrieve* only what is relevant to the current turn — but that idea is large enough to be Chapter 6.

A cultural aside that earns its place: the oral transmission of the Vedas faced exactly this problem — preserve a long "conversation" across a lossy channel (human memory) for three thousand years. The solution was not compression but *redundancy with checking*: recitation in multiple interlocking patterns (the *pāṭha* systems — forwards, backwards, pairwise), so any reciter's drift was caught by disagreement with another pattern. Hold that thought: when Chapter 9 asks how to trust a lossy, drifting process, the answer — redundancy plus cross-checking, never trust a single pass — is three millennia old.

## And now the code, which we could have written blind

The state machine above, transcribed. In modern LangChain, conversation state is handled by LangGraph's persistence layer; notice how every API element answers to a piece of our model:

```python
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.graph import StateGraph, MessagesState, START

def call_model(state: MessagesState):
    return {"messages": model.invoke(state["messages"])}   # replay ALL, append reply

graph = (StateGraph(MessagesState)
         .add_node("chat", call_model)
         .add_edge(START, "chat")
         .compile(checkpointer=InMemorySaver()))

config = {"configurable": {"thread_id": "customer-42"}}
graph.invoke({"messages": [("human", "My name is Pradipta.")]}, config)
graph.invoke({"messages": [("human", "What is my name?")]}, config)   # it "remembers"
```

Decode it with the chapter's vocabulary: `MessagesState` *is* the state variable `⟨m₁...mₙ⟩`. `call_model` *is* the transition. The `checkpointer` is persistence for the state variable — swap `InMemorySaver` for a Postgres-backed saver and the conversation survives a process crash, because the state was never in the model and so never needed the model to survive. And `thread_id` answers a question the naive view cannot even ask: *which* conversation? One state machine per thread; the id selects the machine.

The forgetting policy is then exactly one honest line in the transition — e.g. trimming before the call:

```python
from langchain_core.messages import trim_messages

def call_model(state: MessagesState):
    recent = trim_messages(state["messages"], max_tokens=2000,
                           strategy="last", token_counter=model)
    return {"messages": model.invoke(recent)}
```

`strategy="last"` is the sliding window, named in code. The compression policy is not buried in framework magic; it is a visible, reviewable decision in your transition function — precisely where a specification-minded engineer wants it.

## The invariants of memory

Stating them is what separates a design from a vibe. Three earn their keep:

- **Persistence invariant.** *A turn acknowledged to the user is never lost by a crash.* This is why checkpointers write *before* responding — the same write-ahead discipline as a database, for the same reason (Lamport would note that we did not invent a new problem, only a new place to have it).
- **Isolation invariant.** *No message from thread A is ever replayed into thread B.* Sounds trivial; it is the single most embarrassing class of chatbot incident in production — one user shown another user's conversation — and it is purely a key-discipline bug, never a model bug.
- **Compression honesty.** *The system never presents summarized memory with the confidence of verbatim memory.* The cheap mechanism: keep provenance — does this fact come from raw messages or from a model-written summary? — so downstream logic (and Chapter 9's checks) can weight it accordingly.

## What we now know precisely

- The model remembers nothing; "memory" = a state variable + a replay policy, owned entirely by your program.
- Memory engineering is lossy compression: keep-all, window, and summarize are three points on a cost/fidelity curve, with named failure modes.
- Checkpointers, thread ids, and trimming are not features to memorize — they are the state machine's persistence, identity, and compression policy, derivable before reading any docs.
- The invariants worth writing down: durability of acknowledged turns, isolation between threads, honesty about compressed memory.

## Think Before You Code

1. Retrieve your Chapter 0 definition of "chatbot." Rewrite it using state-machine vocabulary: state, transition, replay policy. Compare drafts. The improvement *is* the chapter.
2. Design (pencil only) the memory policy for a banking assistant whose conversations span months: what is kept verbatim, what is summarized, what must *never* be summarized? (Consider: "I authorize the transfer" — may that sentence survive only as a paraphrase? Who answers that question — engineering, or compliance?)
3. The isolation invariant fails in a deployment: messages leak across threads under load. The model is, by Chapter 2, stateless — so list every component that *could* hold the bug. Notice how short the list is. That shortness is the state-machine view paying you.

---

[← Chapter 4](04-chains-composition.md) · [Next: Chapter 6 — RAG: Enlarging the Knowledge Boundary →](06-rag.md)
