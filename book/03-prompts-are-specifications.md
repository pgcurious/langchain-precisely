# Chapter 3 — Prompts Are Specifications

> "Writing is nature's way of letting you know how sloppy your thinking is. Mathematics is nature's way of letting you know how sloppy your writing is."
> — Leslie Lamport

## The strangest interpreter ever shipped

A prompt is a program. It is written in natural language, and it is executed by the strangest interpreter in the history of computing: one that is nondeterministic, has read most of the internet, cannot be stepped through with a debugger, and — crucially — **never throws a syntax error.**

Sit with that last property. Every programming language you have used rejects nonsense: forget a parenthesis and the compiler objects. Natural language has no compiler. Hand the model a vague, contradictory, underspecified prompt and it will not complain — it will *fill the gaps with probable text* and answer anyway. The error does not surface at compile time or at call time. It surfaces three weeks later, as a confident wrong answer in front of a customer.

So the discipline that compilers enforce for free in Java, **you** must enforce by hand in prompts. Lamport's quote above was about mathematics revealing sloppy writing. The LLM era inverts the punishment: sloppy writing is no longer revealed at all — it is silently *executed*. That makes the writing discipline more necessary, not less.

**Definition.** A *prompt* is a specification, written in natural language, of the text the model should produce. Like every specification, it is judged by one standard: **could a diligent reader, knowing nothing you didn't write down, produce what you wanted?** The model is precisely that reader — diligent, vastly well-read, and utterly without access to your unstated intentions.

## Underspecification: where hallucinations are invited

Chapter 2 defined hallucination as the developer assuming a stronger spec than the model offers. Prompts are where the assuming happens. Consider:

> "Summarize this contract."

For whom? At what length? Preserving which obligations? May the summary omit the indemnity clause? Is "the parties agree to..." legal boilerplate or the entire point? Every one of these unanswered questions is a degree of freedom, and the model **will** resolve every degree of freedom you leave open — by sampling from what is *probable*, not from what you *meant*. An underspecified prompt is not a shorter spec. It is a longer list of decisions delegated, silently, to a random process.

The repair is ordinary specification hygiene, the same hygiene Lamport demanded of engineers:

> "Summarize this contract in at most 200 words for a non-lawyer. Preserve: parties, payment amounts, deadlines, termination conditions. If a clause is ambiguous, say 'ambiguous' rather than interpreting it. Do not add facts not present in the contract."

Note the last sentence: it is an **invariant, stated in the spec itself**. We will see in Chapter 9 that stating it is necessary but not sufficient — invariants must also be *checked* — but the spec is where they are born.

## Templates: separating the fixed from the variable

Once you see prompts as specifications, the next move is forced. A specification has a fixed part (the rules) and parameters (this contract, this question, this customer). In programming we call that separation a *function signature*. In LangChain it is called a **prompt template**:

```python
from langchain_core.prompts import ChatPromptTemplate

prompt = ChatPromptTemplate.from_messages([
    ("system",
     "You are a contract analyst. Summarize in at most {max_words} words "
     "for a non-lawyer. Preserve parties, amounts, deadlines, termination. "
     "Do not add facts not present in the contract."),
    ("human", "{contract_text}"),
])
```

A template is a function: `prompt : {max_words, contract_text} → messages`. Deterministic, testable, version-controllable — everything the model itself is not. This is a pattern worth naming, because it is the whole framework in miniature: **LangChain's job is to maximize the deterministic surface area around the nondeterministic core.** Each chapter from here on adds another deterministic layer.

Two practical corollaries fall out of the function view:

- **The template is code. Review it like code.** A one-word change to a system prompt is a semantic change to your program. It belongs in version control, behind code review, with an evaluation run (Chapter 9) — not edited live in a dashboard at 6 p.m. on a Friday.
- **Instructions and data travel in different slots.** The system message carries *your* spec; the human message carries *the user's* input. Keeping them in separate messages is not tidiness — it is the model's only signal for who said what. When user-supplied text can masquerade as instructions, you get *prompt injection*, the Byzantine input problem of Chapter 9.

## Structured output: giving the spec a return type

A specification without a return type is half a specification. "Tell me about this transaction" invites an essay; downstream code cannot consume an essay. The fix is the same one typed languages discovered decades ago — declare the output type:

```python
from pydantic import BaseModel, Field

class TransactionRisk(BaseModel):
    risk_level: str = Field(description="one of: low, medium, high")
    reasons: list[str] = Field(description="evidence found in the transaction")
    needs_human_review: bool

structured_model = model.with_structured_output(TransactionRisk)
result = structured_model.invoke("Assess: wire of $9,900 sent twice, 3 minutes apart")
# result is a TransactionRisk object, not prose
```

`with_structured_output` is the boundary between the linguistic world and the programmatic one: prose goes in, a *typed value* comes out, and the model is constrained (and validated) against the schema. Lamport's framing applies exactly — a type is the cheapest invariant you will ever buy. `needs_human_review: bool` cannot come back as "well, it depends," and an entire genus of parsing bugs is extinguished at the boundary.

One caution, in the book's spirit of stating tradeoffs: the schema constrains *form*, not *truth*. A structured hallucination is still a hallucination — it is merely machine-readable now, which means it travels further before a human notices. Validation of form happens here; validation of substance waits for Chapter 9.

## What we now know precisely

- A prompt is a natural-language specification executed by an interpreter that never raises syntax errors — so every gap is filled with probable text, silently.
- A prompt template is a deterministic function from parameters to messages; it is code and must be governed as code.
- Instruction/data separation via message roles is a security boundary, not a formatting convention.
- Structured output gives the specification a return type; types are the cheapest invariants available, and they constrain form, not truth.

## Think Before You Code

1. With paper and pencil, write a prompt instructing a model to extract action items from a meeting transcript. Now exchange it with a colleague (or re-read it tomorrow) and list every decision the prompt leaves open. Count them. That number is how many coin-flips you delegated.
2. The chapter claims a prompt template should go through code review. Write the *checklist* a reviewer should apply to a prompt diff. (Start: which invariants did this change weaken? What evaluation was re-run?)
3. Find the flaw: a teammate says "we use structured output, so the model can't hallucinate anymore." Refute it in two sentences using this chapter's definitions.

---

[← Chapter 2](02-the-llm-precisely.md) · [Next: Chapter 4 — Chains: An Algebra of Composition →](04-chains-composition.md)
