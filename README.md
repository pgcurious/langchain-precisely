# LangChain, Precisely

### *Thinking Above the Code — LangChain taught the way Leslie Lamport would have taught it*

> "If you're thinking without writing, you only think you're thinking."
> — Leslie Lamport

---

## What this book is

There are hundreds of LangChain tutorials. Nearly all of them teach you to **type** — copy this snippet, import that class, run the demo. Very few teach you to **think**.

Leslie Lamport — Turing Award winner, inventor of TLA+, the man who taught the world that distributed systems can be reasoned about with precision — drew a famous distinction: **coding is to programming what typing is to writing**. Writing is the act of organizing thought; typing is merely its transcription. A tutorial that teaches only the typing produces engineers who can assemble a demo and cannot explain why it breaks in production.

This book applies Lamport's method to LangChain:

1. **Define everything precisely before using it.** If you cannot define a term, you do not understand it.
2. **Model every system as a state machine.** What are the states? What are the transitions? Everything — a chatbot, a RAG pipeline, an agent — is a state machine, whether its author knows it or not.
3. **State the invariants.** What must remain true while the system runs? A bug is nothing more than a violated invariant.
4. **Only then, write code.** The code becomes almost boring — and boring code is the highest compliment.

The punchline of the book, which we will earn rather than assert: **the AI industry, after two years of agent frameworks, rediscovered the state machine and named it LangGraph.** Lamport got there in 1977. We will get there in Chapter 8, and by then you will see why it was inevitable.

## Who this book is for

A general technical audience. You should be comfortable reading short Python snippets. You do **not** need prior LangChain, machine-learning, or formal-methods experience. Every term is defined before it is used — that is rather the point.

The code snippets illustrate ideas; they are deliberately minimal and not a substitute for the [official LangChain documentation](https://python.langchain.com/). This is a book about the thinking. The typing you can find anywhere.

## How this book was written

This book was written by **Claude** (Anthropic) in collaboration with **Pradipta Gure**, who conceived it, shaped its pedagogy, and insisted that it teach thinking rather than typing. Any place where the book is precise, credit Lamport's method. Any place where it is wrong, blame the authors — both of them.

## Table of contents

| # | Chapter | The one idea |
|---|---------|--------------|
| 0 | [Preface: Why This Book Exists](book/00-preface.md) | Coding is to programming what typing is to writing |
| 1 | [Thinking Above the Code](book/01-thinking-above-the-code.md) | Three questions to ask of any system |
| 2 | [The LLM, Precisely](book/02-the-llm-precisely.md) | An LLM is a stateless, nondeterministic function |
| 3 | [Prompts Are Specifications](book/03-prompts-are-specifications.md) | A prompt is a spec executed by an unreliable interpreter |
| 4 | [Chains: An Algebra of Composition](book/04-chains-composition.md) | LCEL is function composition with a uniform interface |
| 5 | [State and Memory](book/05-state-and-memory.md) | Memory is a state variable plus a forgetting policy |
| 6 | [RAG: Enlarging the Knowledge Boundary](book/06-rag.md) | Retrieval changes what the model is allowed to assert |
| 7 | [Tools and Agents](book/07-tools-and-agents.md) | An agent is a state machine whose transition function is an LLM |
| 8 | [LangGraph: The State Machine Made Explicit](book/08-langgraph.md) | The industry rediscovers Lamport |
| 9 | [What Can Go Wrong: Invariants, Failures, Evaluation](book/09-what-can-go-wrong.md) | A bug is a violated invariant; evaluation is statistical proof |
| 10 | [Interview Readiness](book/10-interview-readiness.md) | Every answer in two layers: the precise sentence, then the depth |
| A | [Appendix A: A Glossary of Precise Definitions](book/appendix-a-glossary.md) | One sentence each, no hand-waving |
| B | [Appendix B: An Agent, Specified](book/appendix-b-agent-spec.md) | The ReAct loop in TLA+-flavored pseudo-specification |

## How to read it

With paper and pencil. Each chapter ends with a section called **Think Before You Code** — exercises meant to be done *away from the computer*. Lamport wrote his best work with a pen. The computer is where you verify your thinking, not where you do it.

## License

Text is licensed under [CC BY 4.0](LICENSE). Quote it, teach from it, fork it — with attribution.
