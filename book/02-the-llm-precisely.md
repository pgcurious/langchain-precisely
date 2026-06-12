# Chapter 2 — The LLM, Precisely

> "A precise definition is not pedantry. It is the difference between knowing what you are talking about and only feeling that you do."
> — the authors, in Lamport's spirit

## The definition

Everything in this book rests on one definition, so we will take it slowly.

**Definition.** A *large language model* is a function
```
M : sequence of tokens → probability distribution over the next token
```
That is all. Not a mind, not a database, not a search engine. A function from a sequence of tokens (roughly: word-pieces) to a probability distribution: given everything so far, how likely is each possible next token?

To produce text, a system applies `M` repeatedly: feed in the sequence, get a distribution, **sample** a token from it, append, repeat. The sampling step is where chance enters. With temperature 0 the sampler (mostly) picks the highest-probability token; with higher temperature it explores. Hence:

**Consequence 1 — Nondeterminism.** The text-producing process built on `M` is a *nondeterministic function*: the same input may yield different outputs. Not because the model is moody, but because sampling from a distribution is the design.

**Consequence 2 — Statelessness.** Look at the definition again. The input is *the sequence*. There is no hidden variable carrying the previous conversation. An LLM remembers **nothing** between calls. Every appearance of memory in every chatbot you have ever used is an illusion produced by machinery *outside* the model — machinery that re-sends history with every call. That machinery is what Chapter 5 is about, and roughly half of why LangChain exists.

**Consequence 3 — No side effects.** `M` reads tokens and emits a distribution. It cannot browse, book flights, or delete your database. When an "AI agent" does those things, some perfectly ordinary code you can read is doing them, *on the model's textual suggestion*. That code is what Chapter 7 is about — and roughly the other half of why LangChain exists.

A useful mnemonic for the whole chapter: **the model proposes; the program disposes.**

## The state machine of a single call

Even one model call is a state machine, and drawing it once inoculates against much confusion:

```
state     = (prompt_tokens, generated_tokens)
initial   = (your_prompt, ⟨⟩)
transition: t ~ M(prompt_tokens + generated_tokens)        — sample next token
            generated_tokens := generated_tokens + ⟨t⟩
halt when : t = STOP  or  len(generated_tokens) = max_tokens
```

Two things become visible that prose hides. First, generation is a *loop*, which is why streaming is natural (you can observe the state after each transition — Chapter 4). Second, the halting condition is explicit, and one branch of it — `max_tokens` — is an engineer-imposed bound. Remember that move: *when you cannot prove a loop terminates, you impose a bound.* It returns, at much higher stakes, in Chapter 7.

## Hallucination, defined precisely

The word "hallucination" is used so loosely it has stopped meaning anything. Let us repair it.

**Definition.** A *hallucination* is an output asserting, as fact, a proposition that is not supported by the model's inputs (its training corpus or the provided context) — delivered with the same fluency as a supported one.

The last clause is the dangerous one. The model's output distribution does not come with a flag marking which sentences are load-bearing. Fluency is uniform; truth is not. And note what the definition does *not* say: it does not say the model malfunctioned. A language model's contract is to produce *probable text*, and probable text is often true text — but the contract is probability, not truth. Hallucination is not the model breaking its specification. **It is the developer assuming a stronger specification than the one the model offers.** Most "AI failures" in production are, on inspection, specification errors of exactly this kind, committed by the human.

This reframing has a practical edge, not just a philosophical one: if hallucination is a gap between the spec you assumed and the spec you got, then the fixes are all spec-side — narrow the claim ("answer only from the provided context"), supply the missing facts (Chapter 6), or check the output against an external invariant (Chapter 9). Yelling at the model is not among the fixes.

## And only now, the code

Having done the thinking, the code is — as promised — almost boring:

```python
from langchain.chat_models import init_chat_model

model = init_chat_model("claude-sonnet-4-6", temperature=0)

response = model.invoke("Define 'invariant' in one sentence.")
print(response.content)
```

Read it against the definitions. `init_chat_model` constructs a wrapper around `M` (provider-agnostic, because the *definition* of an LLM is provider-agnostic — the interface follows the math). `temperature=0` shrinks, but does not eliminate, nondeterminism. `invoke` is one application of the generation loop. And `model` holds no conversation state: invoke it twice and the second call knows nothing of the first. Every line is a consequence we had already derived.

One more snippet, because it will matter later — messages, not strings:

```python
from langchain_core.messages import HumanMessage, SystemMessage

response = model.invoke([
    SystemMessage("You answer in exactly one sentence."),
    HumanMessage("What is a state machine?"),
])
```

A chat model's input sequence is structured into *roles* (system, human, AI, tool). Why? Because the input is the **only** channel into a stateless function — so every distinction we care about (instructions vs. data vs. history vs. tool results) must be encoded *in* the input. The message-list type is not API decoration. It is the direct consequence of Consequence 2.

## What we now know precisely

| Claim | Status |
|---|---|
| An LLM is a function from token sequences to a next-token distribution | definition |
| Generation is a loop; an engineer-imposed bound guarantees it halts | derived |
| The model is stateless; all memory lives outside it | derived — drives Ch. 5 |
| The model has no side effects; all actions live outside it | derived — drives Ch. 7 |
| Hallucination is the developer assuming a stronger spec than offered | definition + argument |

## Think Before You Code

1. With paper and pencil: a colleague says "the model remembered what I told it yesterday." List every mechanism — outside the model — that could produce this illusion. (There are at least three; Chapter 5 names them.)
2. Your bank's chatbot states your loan eligibility incorrectly but fluently. Using this chapter's definitions, write one sentence assigning the failure to: the model, the specification, or the surrounding program. Defend the assignment.
3. Temperature 0 still does not guarantee bit-identical outputs across runs on real serving stacks. Before looking it up, hypothesize why. (Hint: think about what else besides sampling can vary between two executions of the same arithmetic on a GPU.)

---

[← Chapter 1](01-thinking-above-the-code.md) · [Next: Chapter 3 — Prompts Are Specifications →](03-prompts-are-specifications.md)
