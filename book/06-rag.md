# Chapter 6 — RAG: Enlarging the Knowledge Boundary

> "State the problem before describing the solution."
> — Leslie Lamport (advice he gave so often it barely needs the attribution)

## State the problem first

A model's knowledge is frozen at training time and bounded by its corpus. Your question may depend on facts outside both — yesterday's outage report, your company's leave policy, clause 14.3 of a contract signed last week. By Chapter 2's definition of hallucination, asking the model anyway is not hoping for knowledge; it is *requesting probable text on a topic where the model has no facts*. The failure is fully predictable from the definitions.

So state the problem the way Lamport would insist:

> Given a question `q` and a private corpus `D` too large to fit in the model's input window, produce an answer supported by `D`.

The window constraint rules out "paste everything." The shape of the solution is then forced: **select** the few fragments of `D` most relevant to `q`, place them into the context, and instruct the model to answer *from them*. That is Retrieval-Augmented Generation. Notice it is not a clever trick; under the constraints, there was hardly anything else it could have been.

**Definition.** *RAG* is the composition `answer(q) = G(q, R(q, D))` — a retrieval function `R` selecting the top-`k` fragments of `D` relevant to `q`, then a generation call `G` conditioned on them. RAG changes what the model is *allowed to assert*: the knowledge boundary moves from "training corpus" to "training corpus ∪ retrieved fragments," with instructions (and, later, checks) pinning assertions to the latter.

## The function nobody had: relevance

Everything above hinges on `R` — and `R` requires something computers never natively had: a measure of *meaning-similarity* between texts. Keyword overlap fails immediately ("How do I get my money back?" shares no keyword with "Refund Policy").

**Definition.** An *embedding* is a function `E : text → ℝᵈ` such that semantic similarity of texts corresponds (approximately) to geometric proximity of their vectors.

Embeddings are learned, not designed — and the word *approximately* is doing load-bearing work that the marketing around RAG omits. The retrieval step inherits all the softness of that approximation: `R` returns the *geometrically nearest* fragments, which are usually, not always, the *semantically relevant* ones. RAG therefore stacks two probabilistic stages — soft retrieval feeding soft generation. Keep that compounding in view; it dictates how the system must be evaluated.

A **vector store** is then just the obvious data structure: pre-compute `E(chunk)` for every chunk of `D`, index the vectors so nearest-neighbor search is fast, and at query time compute `E(q)` and look up the neighbors. (At scale the index search is itself approximate — a third softness — accepted for speed.)

## The pipeline, derived then typed

Two phases fall out of the analysis. **Ingestion** (offline, once per document): load documents → split into chunks → embed → index. **Query** (online, per question): embed the question → retrieve top-k → generate. In LangChain, almost verbatim:

```python
# ---- Ingestion ----
from langchain_community.document_loaders import PyPDFLoader
from langchain_text_splitters import RecursiveCharacterTextSplitter
from langchain_openai import OpenAIEmbeddings          # any embedding provider
from langchain_core.vectorstores import InMemoryVectorStore

docs   = PyPDFLoader("leave-policy.pdf").load()
chunks = RecursiveCharacterTextSplitter(chunk_size=1000, chunk_overlap=150).split_documents(docs)
store  = InMemoryVectorStore.from_documents(chunks, OpenAIEmbeddings())

# ---- Query ----
retriever = store.as_retriever(search_kwargs={"k": 4})

rag_prompt = ChatPromptTemplate.from_messages([
    ("system", "Answer ONLY from the context below. If the context does not "
               "contain the answer, say you don't know.\n\nContext:\n{context}"),
    ("human", "{question}"),
])

rag_chain = (
    {"context": retriever | format_docs, "question": RunnablePassthrough()}
    | rag_prompt | model | StrOutputParser()
)
rag_chain.invoke("How many casual leaves carry over to next year?")
```

Read it through the algebra of Chapter 4: a retriever is a Runnable (`question → documents`), so it composes with `|` like everything else, and the dict literal is `RunnableParallel` routing the question both to retrieval and straight through. No new concepts — only the old algebra meeting the new function `R`.

## Chunking: the decision disguised as a chore

Why split documents at all? The window constraint (whole documents don't fit) plus a subtler reason: an embedding compresses a text into *one* point in space, and a 50-page document is not *about* one thing. Embedding it whole averages all its topics into a gray, retrieval-useless blur. Chunks must be small enough to be about one thing.

But small chunks lose context: clause 14.3 retrieved alone may say "the aforementioned penalty doubles," with the aforementioned forever out of frame. So chunk size is a genuine tradeoff —

| | small chunks | large chunks |
|---|---|---|
| embedding sharpness | high (one topic per point) | low (topics averaged) |
| context per retrieved hit | low — referents missing | high |
| hits per token budget | many | few |

— and `chunk_overlap`, that innocuous parameter, is redundancy against cutting a sentence's meaning in half at a boundary. There is no universal answer; there is only your corpus, measured (Chapter 9). The practiced eye reads `chunk_size=1000` in a diff and asks "measured, or copied from a tutorial?" — exactly the question reviewers should ask of every "magic" constant in any system. Mature variants exist on every axis — retrieve small chunks but hand their parent sections to the model, rewrite vague queries before embedding, re-rank candidates with a second model, hybrid keyword+vector search — and each is a targeted patch to one specific softness named above. Patches, note, that you can now *locate* rather than memorize: each one strengthens either `E`, `R`, or the question itself.

## The invariant that defines the whole enterprise

Why did the organization build RAG instead of letting the model freestyle? For one property:

> **Groundedness.** Every factual assertion in the answer is supported by the retrieved context.

State it and the engineering agenda writes itself. The prompt *requests* groundedness ("answer only from the context") — but Chapter 3 taught us that a prompt is a spec executed by an unreliable interpreter, so requesting is not ensuring. The honest design treats groundedness like any safety property: request it in the spec, then **check** it — sample outputs, verify their claims appear in the retrieved chunks (a second model call can do this cheaply), and measure the violation rate as a number that goes on a dashboard. A RAG system shipped without a groundedness number is a RAG system whose central property is unmeasured — which, Lamport would say, is a strange thing to call engineering. The machinery of such checking is Chapter 9's subject.

(And the "I don't know" branch in the prompt is not politeness. It is the system's *escape hatch from forced assertion* — the difference between a librarian who says "we don't carry that journal" and one who fabricates a citation rather than disappoint you. Retrieval will sometimes return nothing relevant; the spec must say what happens then, or the model will fill that gap too — with probable text.)

## What we now know precisely

- RAG is forced by two constraints: frozen model knowledge and a finite window. Solution shape: retrieve-then-generate, `G(q, R(q, D))`.
- Embeddings turn meaning-similarity into geometry — *approximately*; RAG stacks that softness on top of generation's, so end-to-end quality is an empirical property, never a structural guarantee.
- Chunking is a real design decision (sharpness vs. context), and its constants must be measured against your corpus, not inherited from tutorials.
- The defining invariant is groundedness; it must be requested in the prompt *and* checked statistically, with an explicit "no answer" branch for failed retrieval.

## Think Before You Code

1. Pencil exercise: your retriever returns the 4 nearest chunks *always* — even when the question is "what's the weather in Kolkata?" and the corpus is HR policy. Trace what `G` receives and what it will probably do. Now redesign `R`'s contract so irrelevance is representable (hint: nearest is not the same as *near*).
2. A teammate proposes skipping chunking by using a model with a million-token window: "just paste the whole corpus." Give the three-line cost/latency/sharpness rebuttal — then name the case where the teammate is *right*.
3. For a bank's internal RAG over compliance circulars: write the groundedness invariant, the isolation invariant (Chapter 5 — circulars differ by department and clearance), and one liveness property. You have just written the first page of a real design review.

---

[← Chapter 5](05-state-and-memory.md) · [Next: Chapter 7 — Tools and Agents →](07-tools-and-agents.md)
