# Appendix B — An Agent, Specified

> "A specification is a contract you write with your future, confused self."

This appendix does the thing the whole book has been circling: writes down a tool-using agent as a formal-flavored specification, in the style of TLA+ (simplified — real TLA+ has sharper edges and a model checker; this is the pedagogical silhouette). The point is not the notation. The point is what becomes *visible* when you force the agent onto paper: every design decision of Chapters 7–9 appears as a line you must either write or consciously omit.

## The specification

A support agent with a set of tools, a step budget, and one dangerous tool requiring approval.

```
---------------------------- MODULE SupportAgent ----------------------------

CONSTANTS
    Tools,            \* the set of available tools
    Dangerous,        \* Dangerous ⊆ Tools: irreversible actions
    MaxSteps          \* the liveness bound

VARIABLES
    messages,         \* the conversation: sequence of (role, content)
    steps,            \* number of model decisions taken
    pending,          \* a tool call awaiting approval, or NONE
    status            \* one of: THINKING, WAITING_APPROVAL, DONE

Init ==
    /\ messages = ⟨ user's request ⟩
    /\ steps    = 0
    /\ pending  = NONE
    /\ status   = THINKING

\* --- The model decides. This is the ONLY nondeterministic action. ---
\* We do not (cannot) specify WHICH choice it makes — only what choices exist.

Decide ==
    /\ status = THINKING
    /\ steps < MaxSteps
    /\ ∃ choice ∈ ToolCalls(Tools) ∪ {Answer} :
        CASE choice = Answer →
                /\ messages' = Append(messages, aiAnswer)
                /\ status'   = DONE
          [] choice ∈ ToolCalls(Dangerous) →
                /\ pending'  = choice
                /\ status'   = WAITING_APPROVAL
          [] OTHER →
                /\ messages' = Append(messages, Execute(choice))
    /\ steps' = steps + 1

\* --- Humans decide about dangerous calls. Also nondeterministic — but human. ---

Approve ==
    /\ status = WAITING_APPROVAL
    /\ messages' = Append(messages, Execute(pending))
    /\ pending'  = NONE
    /\ status'   = THINKING

Reject ==
    /\ status = WAITING_APPROVAL
    /\ messages' = Append(messages, "request denied")
    /\ pending'  = NONE
    /\ status'   = THINKING

\* --- The budget exhausts. The system, not the model, ends the loop. ---

GiveUp ==
    /\ status = THINKING
    /\ steps ≥ MaxSteps
    /\ messages' = Append(messages, escalationToHuman)
    /\ status'   = DONE

Next == Decide ∨ Approve ∨ Reject ∨ GiveUp

\* ----------------------------- PROPERTIES -----------------------------

SafetyInvariant ==
    \* No dangerous tool ever executes without passing through approval.
    ∀ m ∈ messages : IsExecution(m, Dangerous) ⇒ ApprovalPreceded(m)

BudgetInvariant ==
    steps ≤ MaxSteps + 1

Termination ==
    \* LIVENESS: every run eventually reaches DONE.
    ◇(status = DONE)

==============================================================================
```

## What the act of writing it forced

Walk the spec and notice that every line is a chapter of this book, now unavoidable:

1. **`Decide` is one action, and it is the only one we refuse to determine.** The specification draws a box around the model's nondeterminism — *choices exist; selection is unspecified* — and everything outside the box is ordinary, verifiable logic. This is "nondeterminism in the values, determinism in the structure" (Chapter 8) as a syntactic fact: the `∃ choice` is the entire LLM, and it is three characters wide.

2. **`Termination` is unprovable without `GiveUp`.** Delete the `GiveUp` action and try to argue `◇(status = DONE)`: you cannot, because nothing compels the model to ever choose `Answer`. The liveness property is satisfiable *only* because the system — not the model — owns an exit. Chapter 7's "step budgets are the only honest liveness guarantee" stops being advice and becomes a proof obligation you can see fail. (And the spec quietly assumes the human eventually acts on `WAITING_APPROVAL` — print the spec and that hidden assumption stares at you: real systems need a timeout transition there too. Paper finds these.)

3. **`SafetyInvariant` mentions no prompt.** The property quantifies over executions in the message log, and it holds because of the `CASE` structure — a dangerous choice has no path to `Execute` except through `Approve`. If your real system enforces this rule only in the system prompt, then your real system's spec would need a line like *"and the model always complies"* — and writing that line down is its own refutation. The discipline of the spec is that wishes become visible as wishes. (Chapter 8's graph `interrupt` is this `CASE` arm, shipped.)

4. **The state is five variables.** Everything the agent is, fits in `(messages, steps, pending, status)` plus constants. When the production incident comes, the search space for "what state was it in?" is this tuple — which is why checkpointing (journal the tuple) and tracing (log the transitions) fall out of the spec rather than being product features you buy. *(Chapters 5, 8, 9.)*

## The honest caveat

A real TLA+ user would now run TLC, the model checker, over small instances — three tools, budget of four — and let it search every reachable state for invariant violations. With an LLM as the transition function we cannot check the *real* `Decide`; we checked the *envelope* of every behavior the model could possibly exhibit, which is precisely the guarantee structure can give and the model cannot. The residue — does the model choose *well* within its envelope? — is not checkable; it is measurable, and that measurement is Chapter 9. The division of labor, one last time: **prove the envelope, measure the behavior.**

That sentence is the book.

---

[← Appendix A](appendix-a-glossary.md) · [Back to contents](../README.md)
