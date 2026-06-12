# Chapter 4 — Chains: An Algebra of Composition

> "The hardest part of programming is not writing the code. It is deciding what the code should do — and the second hardest is making the pieces fit without surprises."

## One interface to rule them all

By now we have three deterministic artifacts — a template (parameters → messages), a model wrapper (messages → AI message), an output parser or schema (AI message → typed value) — and a problem as old as software: how do pieces fit together?

Lamport's answer to complexity was never "more features." It was *uniformity*: describe everything in the same simple terms, and composition becomes trivial. In TLA+, everything — from a mutex to a database — is a formula. In LangChain, everything is a **Runnable**:

**Definition.** A *Runnable* is any component implementing one logical operation, `invoke : Input → Output`, plus mechanically derived variants: `batch` (many inputs at once), `stream` (the output revealed incrementally), and async forms of each.

That is the entire interface. A prompt template is a Runnable. A model is a Runnable. A parser is a Runnable. A retriever (Chapter 6) is a Runnable. An entire assembled application is a Runnable. When everything speaks `invoke`, anything can compose with anything — and *composition itself* yields a Runnable, so the algebra is closed.

## The algebra

Three operators generate essentially everything LangChain calls "LCEL" (LangChain Expression Language). Stated as algebra first, Python second:

**Sequence (composition).** If `f : A → B` and `g : B → C`, then `f | g : A → C` — run `f`, feed its output to `g`. This is function composition, `g ∘ f`, wearing a Unix pipe costume:

```python
chain = prompt | model | parser        # params → messages → AIMessage → typed value
result = chain.invoke({"contract_text": text, "max_words": 200})
```

**Parallel (product).** If `f : A → B` and `g : A → C`, then `{f, g} : A → (B, C)` — same input to both, outputs gathered into a dict:

```python
from langchain_core.runnables import RunnableParallel

analysis = RunnableParallel(summary=summary_chain, risks=risk_chain)
# one contract in → {"summary": ..., "risks": ...} out
```

**Branch (case analysis).** Route the input to one of several Runnables based on a predicate — an `if/elif/else` lifted into the algebra. (Plain functions join the algebra too: any `lambda` dropped into a chain is auto-wrapped into a Runnable.)

Why care that this is algebra and not just plumbing? Because algebra gives you **local reasoning**. To verify `prompt | model | parser`, you check three small contracts — the output type of each matches the input type of the next — and you are done. You never re-reason about the whole. In Lamport's terms, the type of each Runnable is its specification, and composition is valid exactly when specifications meet. When a chain breaks, the break is *at a seam*, and the seams are explicit. Compare debugging a 400-line script in which prompt-building, model-calling, and parsing are interleaved: there, every line can touch every other, and reasoning is global or nothing.

## Streaming: observing the loop mid-flight

Recall from Chapter 2 that generation is a loop — token by token. `stream` is just permission to observe the state after each transition rather than only at the end:

```python
for chunk in chain.stream({"contract_text": text, "max_words": 200}):
    print(chunk, end="")
```

The composition machinery earns its keep here: a pipeline of Runnables streams *end-to-end* automatically where the components allow it, because each stage knows how to pass increments along. You wrote no streaming code. The uniform interface wrote it for you — the practical dividend of insisting, Lamport-style, that everything be the same kind of thing.

## What a chain is not

A definition is sharpened by its negative space. A chain is a **fixed composition, decided before execution**: the data flows `prompt → model → parser` every single time, and no output of the model can change the *route*. The model fills in text; it does not choose what happens next.

**Definition.** A *chain* is a directed acyclic graph of Runnables, fixed at construction time. The LLM participates in the computation but not in the control flow.

Hold that boundary firmly, because it is the book's next hinge. The moment you let the model's output decide *which Runnable runs next* — loop again? call a tool? stop? — you have left the algebra of fixed pipelines and entered the world of state machines whose transition function is a model. That is an **agent** (Chapter 7), and it buys flexibility at the price of every guarantee in this chapter. Knowing exactly which side of the boundary your system sits on is, in interviews and in production alike, the difference between an architect and a typist.

## What we now know precisely

- One interface (`invoke`/`batch`/`stream`) makes every component composable; composition is closed (a chain is itself a Runnable).
- `|` is function composition; `RunnableParallel` is a product; branching is case analysis. LCEL is a small algebra, not a new language.
- The algebra buys *local reasoning*: verify seams, not wholes.
- A chain's control flow is fixed before execution. The model computes values, never the route. Agents are precisely the violation of this sentence.

## Think Before You Code

1. With pencil only: a pipeline must take a customer email and produce `{category, sentiment, draft_reply}`, where the draft reply depends on the category but sentiment and category are independent. Draw it using only sequence, parallel, and branch. Annotate every edge with its type. (If two edges carry "some dict," you are not done.)
2. `f | g` requires output(f) = input(g). Templates and parsers declare types; prompts written in English do not. Where, then, can a chain *still* break at runtime despite the algebra? Name the seam the type system cannot see.
3. Argue in three sentences, to a skeptical senior engineer, why `prompt | model | parser` is more testable than one function that does all three — *without* using the word "modular." (Forcing the real reason out of the buzzword is the exercise.)

---

[← Chapter 3](03-prompts-are-specifications.md) · [Next: Chapter 5 — State and Memory →](05-state-and-memory.md)
