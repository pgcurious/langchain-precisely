# Chapter 10 — Interview Readiness

> "If you can't state it in one precise sentence, you don't get to use two vague ones."

## How to use this chapter

Interviewers at strong companies are not testing whether you have memorized LangChain's API — the API will have changed by your start date. They are testing whether you possess a *model* of LLM systems that survives contact with novel questions. That is what the previous nine chapters built; this chapter rehearses deploying it under time pressure.

Every answer below comes in two layers, and you should practice delivering them in this order:

- **The sentence.** One precise sentence. Definitions, not vibes. This is what separates you in the first ten seconds.
- **The depth.** The tradeoff, the failure mode, the invariant — delivered *unprompted*, because naming the cost of your own proposal is the single strongest senior signal there is.

The meta-rule for the whole chapter: **when stuck, draw the state machine.** States, transitions, invariants. Every question below dissolves under those three questions, because — as the book has argued since Chapter 1 — every system does.

---

## Part 1 — Definitions, rapid fire

You should be able to deliver each sentence cold. Each is defended in the chapter cited.

| Term | The sentence | Ch. |
|---|---|---|
| LLM | A stateless function from a token sequence to a probability distribution over the next token; sampling makes generation nondeterministic. | 2 |
| Hallucination | Fluent assertion of a proposition unsupported by training data or context — usually the developer assuming a stronger spec than the model offers. | 2 |
| Prompt | A natural-language specification executed by a nondeterministic interpreter that never raises syntax errors, so every gap is filled with probable text. | 3 |
| Prompt template | A deterministic function from parameters to messages; it is code and must be governed as code. | 3 |
| Structured output | Giving the specification a return type; it constrains form, not truth. | 3 |
| Runnable / LCEL | One uniform interface (`invoke`/`batch`/`stream`) making components composable; `\|` is function composition, closed under composition. | 4 |
| Chain | A DAG of Runnables fixed at construction; the model computes values, never the route. | 4 |
| Memory | A state variable of messages plus a replay (forgetting) policy; the model itself remembers nothing. | 5 |
| Embedding | A learned function from text to vectors such that semantic similarity is approximately geometric proximity. | 6 |
| RAG | Retrieve-then-generate, `G(q, R(q,D))`; it moves the model's knowledge boundary and creates the groundedness obligation. | 6 |
| Tool | A typed signature plus a natural-language description (a spec the model reads) plus an implementation only your code executes. | 7 |
| Agent | A state machine whose transition function is computed by an LLM — nondeterminism in control flow, not just values. | 7 |
| LangGraph | The state machine made explicit: state schema, nodes as transitions, conditional edges as guards, checkpointer as durable state. | 8 |
| Safety / liveness | Nothing bad ever happens / something good eventually happens; agents need bounds for the latter and code-level gates for the former. | 1, 7 |
| Evaluation | The statistical form of proof: invariant → metric, proof → dataset, proof-check → deploy gate. | 9 |

## Part 2 — Conceptual probes (and the trap inside each)

**"How does a chatbot remember the conversation?"**
*Sentence:* It doesn't — the model is stateless; the application holds the history as a state variable and replays it into every call.
*Depth:* Replay cost grows with conversation length, so memory is a lossy-compression problem; window vs. summarization tradeoffs, summary drift, and the isolation invariant (thread A never leaks into thread B). *Trap:* candidates who say "the model remembers context" have failed the question in four words.

**"When would you use an agent vs. a chain?"**
*Sentence:* A chain fixes control flow at construction; an agent hands control flow to the model — so I use an agent only when the path genuinely cannot be known in advance.
*Depth:* Each step of model-owned routing surrenders predictability of cost, latency, and termination; most production "agents" should be chains or graphs with one small model-routed region. Demonstrating eagerness to *not* use an agent is the senior signal.

**"Why did your RAG system give a wrong answer even though the right document was in the store?"**
*Sentence:* RAG stacks two probabilistic stages — retrieval and generation — so I'd first bisect: did `R` fail to fetch it, or did `G` fail to use it?
*Depth:* Trace-driven diagnosis: inspect what was actually retrieved. `R` failures → chunking sharpness, embedding mismatch, query phrasing (rewrite/hybrid/re-rank). `G` failures → context placement, conflicting instructions, groundedness checking. *Trap:* answering only "improve the prompt" reveals you've never debugged one.

**"What stops your agent from doing something dangerous?"**
*Sentence:* Nothing in the prompt — prompts are requests; safety lives in code-level argument validation, structural approval gates, and least-privilege credentials, so a catastrophic call fails even if the model is fully fooled.
*Depth:* Prompt injection as Byzantine input (the model takes commands from its data plane); design for blast radius, not for "it won't happen." Quote your own threat drill, not a vendor's.

**"How do you test something nondeterministic?"**
*Sentence:* You convert invariants into metrics over a curated dataset and gate deployments on the diff — statistical proof obligations in place of unit-test certainty.
*Depth:* Property-based assertions, not string equality; LLM-as-judge with human calibration; the eval dataset as the executable specification; tracing for replayability. Mention that prompt edits go through this gate exactly as code goes through CI.

## Part 3 — System design, the Lamport way

The universal opening move, regardless of the prompt ("design a support bot," "design enterprise document Q&A," "design an AI workflow for loan approvals"): **specify before architecting.** Out loud:

1. **State.** What does the system carry? (threads, documents, budgets, approvals)
2. **Transitions.** What steps exist, and — the key line — *which transitions does the model own, and which does the structure own?*
3. **Invariants.** What must never happen (safety), what must always eventually happen (liveness), and *how each is enforced and measured*.

Then draw the graph. A worked sketch — "design a customer-support assistant for a bank":

- **State:** `(thread_id, messages, customer_identity, retrieved_policies, pending_action, escalation_flag)`. Checkpointed; thread-isolated (state the isolation invariant aloud — interviewers at banks sit up).
- **Structure:** a graph, not a free agent. Identify → classify (informational vs. transactional) → informational path runs RAG over policy docs with groundedness checking; transactional path gathers parameters via model, but executes through tools whose code enforces limits, with a human-approval `interrupt` before anything irreversible.
- **Invariants, enforced + measured:** no transaction above threshold without human approval (graph structure + tool code + credentials — three layers, name all three); answers grounded in current policy versions (eval metric, deploy gate); every turn durable and replayable (checkpointer + traces, the audit story).
- **The close:** name the costs *unprompted* — latency added by checks, the eval dataset that must be curated and maintained, the model-upgrade re-certification process. Closing with your own design's price tag is what "senior" sounds like.

Variants to rehearse on paper: document Q&A with per-department access control (isolation invariant moves to the retriever — filter *before* similarity search, never after generation); a research agent with a cost budget (budget as a state variable guarded by an edge, not a prayer in the prompt); a multi-agent pipeline (nodes that are themselves graphs — composition, nothing new).

## Part 4 — The tradeoff table

Senior interviews are won on tradeoffs delivered without being asked. The pattern for all of them: *name what each side buys, name what it costs, name the measurement that would decide.*

| Decision | The two-sided sentence |
|---|---|
| RAG vs. fine-tuning | RAG changes what the model *knows* (cheap to update, auditable, per-query cost); fine-tuning changes how it *behaves* (style, format, domain reflexes — expensive to update, hard to audit). Knowledge that changes weekly → RAG; behavior that never changes → fine-tune; most real systems → RAG first, fine-tune only with eval evidence. |
| Bigger context window vs. retrieval | Stuffing the window pays in tokens, latency, and attention dilution on every call; retrieval pays once in infrastructure. Window for small stable corpora; retrieval for large or per-user ones. |
| Agent vs. graph with model-routed regions | Full agent maximizes flexibility and minimizes guarantees; the graph lets you buy back exactly the guarantees your invariants demand. Default to the graph; concede regions to the model deliberately. |
| Framework vs. raw API calls | LangChain buys uniform composition, streaming, persistence, and ecosystem integration; it costs abstraction depth in debugging and version churn. For one model call, the framework is overhead; for stateful, multi-step, observable systems, rebuilding it by hand is just writing a worse framework. Knowing *when not to use it* is the answer that gets remembered. |
| Self-hosted vs. API models | Control, data residency, fixed cost vs. frontier capability, zero ops, elastic scale. In regulated industries, residency may decide before engineering gets a vote — saying so signals you've shipped in one. |

## Part 5 — Behavioral, in one paragraph

When asked "tell me about a hard LLM bug," structure the story as this book structured everything: *the invariant that was violated, the state machine that localized it, the measurement that confirmed the fix.* ("Replies leaked across user threads under load. The model is stateless, so the bug had to live in the replay layer — that one sentence cut the search space to the checkpointer keying. Fixed the thread-id derivation, added an isolation test to the eval gate.") Three sentences, and you have demonstrated the entire discipline. The story's *shape* is the credential.

## Think Before You Code (final)

1. Run a mock interview against this chapter: have a friend pick five rows of Part 1 at random. Deliver each sentence cold, then one piece of depth. Record yourself. The hesitations are your reading list.
2. Take the strangest system you can think of — a wedding planner, a fantasy-cricket auction bot, a temple queue manager — and run Part 3's opening move on it, on paper, in ten minutes. The method's value is that it works on systems no tutorial has ever covered. That is the point of methods.
3. Write your own Part 5 paragraph from a real incident in your career, in exactly three sentences: invariant, localization, measurement. Memorize nothing else from this chapter; internalize that shape.

---

[← Chapter 9](09-what-can-go-wrong.md) · [Appendix A: Glossary →](appendix-a-glossary.md)
