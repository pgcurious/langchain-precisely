# Appendix A — A Glossary of Precise Definitions

One sentence each. If a sentence here feels insufficient, the cited chapter carries the argument; if a sentence here feels wrong, write to the authors — a glossary that cannot be attacked is a glossary nobody read.

**Agent** — A state machine whose transition function is computed by an LLM: the model reads the state (messages) and chooses the next action, including whether to halt. *(Ch. 7)*

**Chain** — A directed acyclic graph of Runnables fixed at construction time; the model computes values within it but never chooses the route. *(Ch. 4)*

**Checkpointer** — The persistence layer that journals graph state after each transition, making conversations and workflows durable, resumable, and replayable. *(Ch. 5, 8)*

**Chunking** — Splitting documents so each piece is about one thing (embedding sharpness) while keeping enough surrounding text to be interpretable (context) — a measured tradeoff, not a default. *(Ch. 6)*

**Embedding** — A learned function `E : text → ℝᵈ` under which semantic similarity corresponds approximately to geometric proximity; the "approximately" is load-bearing. *(Ch. 6)*

**Evaluation** — The statistical form of proof for systems containing a distribution: invariants become metrics, the proof becomes a curated dataset, and the proof-check becomes a deploy gate. *(Ch. 9)*

**Groundedness** — The invariant that every factual assertion in an answer is supported by the supplied context; requested in the prompt, enforced only by checking. *(Ch. 6, 9)*

**Guard / conditional edge** — A predicate on the state that determines which transition may fire next; in LangGraph, the place where control flow is law rather than request. *(Ch. 8)*

**Hallucination** — Fluent assertion of a proposition unsupported by the model's training data or provided context; in practice, usually the developer assuming a stronger specification than the model offers. *(Ch. 2)*

**Invariant** — A property that holds in every reachable state of a system; a bug is precisely the reaching of a state that violates one. *(Ch. 1)*

**LangGraph** — LangChain's explicit state-machine runtime: a state schema, nodes as transitions, conditional edges as guards, compiled with optional checkpointing. *(Ch. 8)*

**LCEL** — LangChain Expression Language: a small algebra over Runnables in which `|` is function composition, parallel is product, and branching is case analysis. *(Ch. 4)*

**Liveness** — The class of properties asserting something good eventually happens (e.g., the agent halts); unobtainable from an LLM by hope, obtainable by imposed bounds. *(Ch. 1, 7)*

**LLM** — A stateless function from a token sequence to a probability distribution over the next token; generation is iterated sampling, hence nondeterministic. *(Ch. 2)*

**Memory** — A state variable holding message history plus a policy for what to replay into the stateless model each call; equivalently, a lossy-compression problem wearing a friendly name. *(Ch. 5)*

**Prompt** — A specification written in natural language and executed by a nondeterministic interpreter that never raises syntax errors, so every omission is silently filled with probable text. *(Ch. 3)*

**Prompt injection** — The exploitation of the fact that instructions and data share one channel: text arriving as data (user input, retrieved documents, tool results) is shaped like instructions and may be followed. *(Ch. 9)*

**Prompt template** — A deterministic function from parameters to messages; the fixed part of the specification, governed as code. *(Ch. 3)*

**RAG** — Retrieve-then-generate, `G(q, R(q, D))`: select the fragments of a corpus relevant to the query, condition generation on them, and thereby move the model's knowledge boundary. *(Ch. 6)*

**ReAct loop** — The agent cycle reason → act → observe → repeat-or-halt; a state machine whose halting is a model decision and must therefore be bounded. *(Ch. 7)*

**Retriever** — A Runnable from a query to a ranked list of documents; the soft, learned component on which RAG's correctness silently depends. *(Ch. 6)*

**Runnable** — Anything implementing `invoke : Input → Output` (with derived `batch`, `stream`, async forms); the uniform interface that makes LangChain an algebra rather than a pile of classes. *(Ch. 4)*

**Safety** — The class of properties asserting nothing bad ever happens; in LLM systems, enforceable only in structure, code, and permissions — never solely in the prompt. *(Ch. 1, 7)*

**State machine** — A set of states, an initial state, and a transition relation; this book's claim, after Lamport, is that every computational system is usefully described as one, and that LLM systems are unusually punishing toward those who decline to. *(Ch. 1)*

**Streaming** — Observing the generation loop's state after each transition instead of only at the halt; in LCEL, propagated end-to-end by the uniform interface. *(Ch. 2, 4)*

**Structured output** — Binding the model's reply to a declared schema, giving the specification a return type; it constrains form, not truth. *(Ch. 3)*

**Temperature** — A sampling parameter scaling how much probability mass flows to less-likely tokens; zero shrinks nondeterminism without abolishing it. *(Ch. 2)*

**Tool** — A typed signature plus a natural-language description plus an implementation, of which the model sees only the first two and emits only requests; execution and responsibility remain with your code. *(Ch. 7)*

**Trace** — The recorded sequence of every prompt, response, tool call, and state transition in a run; the flight recorder that makes a nondeterministic system replayable and therefore debuggable. *(Ch. 9)*

**Vector store** — An index of embedded chunks supporting fast nearest-neighbor search; the data structure that makes the retriever's geometry practical at scale. *(Ch. 6)*

---

[← Chapter 10](10-interview-readiness.md) · [Appendix B: An Agent, Specified →](appendix-b-agent-spec.md)
