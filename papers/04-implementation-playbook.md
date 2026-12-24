# Artifact 4 — Implementation Playbook with Working Code Snippets

## 1. Environment Setup

This playbook covers three patterns: a minimal conversational chatbot, a RAG chatbot, and a tool-using customer-support chatbot. Every snippet below runs after the setup in this section. Every placeholder is marked in ALL_CAPS or with angle brackets.

### 1.1 Virtual environment

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
python -m pip install --upgrade pip
```

### 1.2 Dependencies

```bash
# Path A — local models (no API key)
pip install openai

# Path B — same SDK, hosted API (no extra install; just set a key later)

# Pattern 2 (RAG) adds:
pip install langchain-text-splitters faiss-cpu numpy
```

Only four packages are needed for the entire playbook. The `openai` client is used for **all** three patterns and **all** three backends, because Ollama and llama.cpp both expose an OpenAI-compatible `/v1` endpoint. That is the single-interface trick that makes model swapping a one-parameter change.

### 1.3 Pull the model (local path)

```bash
# Pick a model name for YOUR hardware — this one is a PLACEHOLDER
ollama pull qwen2.5:7b-instruct-q4_K_M

# Embedding model for the RAG pattern
ollama pull nomic-embed-text
```

If you prefer llama.cpp's server rather than Ollama:

```bash
llama-server -m <PATH_TO_MODEL.gguf> -c 8192 --port 8080
```

### 1.4 Environment variables

```bash
export LLM_BASE_URL="http://localhost:11434/v1"     # Ollama
export LLM_API_KEY="ollama"                          # Ollama ignores the value
export LLM_MODEL="qwen2.5:7b-instruct-q4_K_M"        # PLACEHOLDER
export EMBED_MODEL="nomic-embed-text"                # PLACEHOLDER
```

For the hosted API path, change only these three:

```bash
export LLM_BASE_URL="https://api.openai.com/v1"
export LLM_API_KEY="<YOUR_API_KEY>"
export LLM_MODEL="<YOUR_HOSTED_MODEL_NAME>"
```

## 2. Pattern 1 — Minimal Conversational Chatbot

### 2.1 Complete code

```python
# pattern1_chat.py
import os
from openai import OpenAI

BASE_URL = os.environ.get("LLM_BASE_URL", "http://localhost:11434/v1")
API_KEY = os.environ.get("LLM_API_KEY", "ollama")
MODEL = os.environ.get("LLM_MODEL", "qwen2.5:7b-instruct-q4_K_M")  # PLACEHOLDER

client = OpenAI(base_url=BASE_URL, api_key=API_KEY)


def chat(session: list[dict], user_message: str, stream: bool = True) -> str:
    """Append one user turn, get one assistant turn, mutate session in place."""
    session.append({"role": "user", "content": user_message})

    if stream:
        reply_parts: list[str] = []
        stream_iter = client.chat.completions.create(
            model=MODEL,
            messages=session,
            stream=True,
            temperature=0.7,
        )
        for chunk in stream_iter:
            if not chunk.choices:
                continue
            delta = chunk.choices[0].delta
            if delta.content:
                print(delta.content, end="", flush=True)
                reply_parts.append(delta.content)
        print()
        reply = "".join(reply_parts)
    else:
        response = client.chat.completions.create(
            model=MODEL,
            messages=session,
            temperature=0.7,
        )
        reply = response.choices[0].message.content or ""

    session.append({"role": "assistant", "content": reply})
    return reply


def main() -> None:
    session: list[dict] = [
        {"role": "system", "content": "You are a concise, friendly assistant."}
    ]
    print("Type 'quit' to exit.\n")
    while True:
        user_input = input("You: ").strip()
        if not user_input:
            continue
        if user_input.lower() in {"quit", "exit"}:
            break
        print("Assistant: ", end="")
        chat(session, user_input)
        print()


if __name__ == "__main__":
    main()
```

### 2.2 Line-by-line explanation

- `BASE_URL`, `API_KEY`, `MODEL` — read from the environment with sensible local defaults. These three values are the entire backend configuration; nothing else in the file changes when you switch backends.
- `client = OpenAI(base_url=..., api_key=...)` — the SDK is pointed at your local endpoint. Ollama accepts any non-empty key; the real provider validates it.
- `session: list[dict]` — the conversation history. The model is stateless; **you** are the memory. Every call resends the whole history, which is why input token counts grow with conversation length.
- `session.append({"role": "user", ...})` — the new turn is added *before* the call, so the model sees it.
- `stream=True` — the server sends partial deltas as they are produced. This is what makes the first token appear quickly instead of after the whole answer.
- `if not chunk.choices: continue` — the final usage-only chunk has an empty `choices` list. Skipping it prevents an `IndexError`.
- `delta.content` — may be `None` on role-only or tool-call chunks, so it is checked before appending.
- `print(..., end="", flush=True)` — renders tokens as they arrive without newlines, and forces the terminal to show them immediately.
- `session.append({"role": "assistant", ...})` — the reply is recorded so the next turn has full context.
- `temperature=0.7` — a middle setting. Lower it for factual or support work; raise it for brainstorming.

### 2.3 Streaming note

Streaming improves **perceived** latency, not throughput. The total time to produce the answer is the same or slightly worse. Use it for conversational and code patterns where a human is watching; skip it for batch or RAG pipelines where nobody reads the intermediate tokens.

### 2.4 The one-parameter model swap

To move from a local Ollama model to a hosted API model, change **one** value:

```bash
export LLM_MODEL="<YOUR_HOSTED_MODEL_NAME>"   # and set LLM_BASE_URL / LLM_API_KEY
```

No code edit. The same call signature works because the endpoint is OpenAI-compatible.

## 3. Pattern 2 — RAG Chatbot

RAG means retrieval-augmented generation: fetch relevant text first, then instruct the model to answer from it. This pattern adds loading, chunking, embedding, an index, retrieval, a grounded prompt, and a guard for empty retrieval.

### 3.1 Complete code

```python
# pattern2_rag.py
import glob
import os

import faiss
import numpy as np
from langchain_text_splitters import RecursiveCharacterTextSplitter
from openai import OpenAI

BASE_URL = os.environ.get("LLM_BASE_URL", "http://localhost:11434/v1")
API_KEY = os.environ.get("LLM_API_KEY", "ollama")
MODEL = os.environ.get("LLM_MODEL", "qwen2.5:7b-instruct-q4_K_M")     # PLACEHOLDER
EMBED_MODEL = os.environ.get("EMBED_MODEL", "nomic-embed-text")       # PLACEHOLDER
CORPUS_DIR = os.environ.get("CORPUS_DIR", "./corpus")                 # PLACEHOLDER

MIN_SCORE = 0.35   # cosine-similarity floor — illustrative, tune on your data

client = OpenAI(base_url=BASE_URL, api_key=API_KEY)


def load_documents(directory: str) -> list[str]:
    docs: list[str] = []
    for path in glob.glob(os.path.join(directory, "**", "*.txt"), recursive=True):
        with open(path, "r", encoding="utf-8", errors="ignore") as handle:
            docs.append(handle.read())
    return docs


def chunk_documents(documents: list[str], size: int = 800, overlap: int = 120) -> list[str]:
    splitter = RecursiveCharacterTextSplitter(
        chunk_size=size,
        chunk_overlap=overlap,
        separators=["\n\n", "\n", ". ", " ", ""],
    )
    chunks: list[str] = []
    for doc in documents:
        chunks.extend(splitter.split_text(doc))
    return chunks


def embed(client: OpenAI, texts: list[str]) -> np.ndarray:
    response = client.embeddings.create(model=EMBED_MODEL, input=texts)
    vectors = np.array([item.embedding for item in response.data], dtype="float32")
    faiss.normalize_L2(vectors)
    return vectors


class VectorStore:
    def __init__(self, client: OpenAI, chunks: list[str]) -> None:
        self.client = client
        self.chunks = chunks
        vectors = embed(client, chunks)
        self.index = faiss.IndexFlatIP(vectors.shape[1])
        self.index.add(vectors)

    def search(self, query: str, k: int = 4) -> list[str]:
        query_vector = embed(self.client, [query])
        scores, indices = self.index.search(query_vector, k)
        kept = [
            self.chunks[idx]
            for idx, score in zip(indices[0], scores[0])
            if idx != -1 and score >= MIN_SCORE
        ]
        return kept


SYSTEM_PROMPT = """Answer the user's question using ONLY the context below.
If the context does not contain the answer, say: "I don't have information
about that in the knowledge base." Do not guess. Cite the passage number.

Context:
{context}
"""


def answer(store: VectorStore, session: list[dict], question: str) -> str:
    passages = store.search(question, k=4)
    if not passages:
        return "I don't have information about that in the knowledge base."

    numbered = "\n\n".join(
        f"[{i + 1}] {text}" for i, text in enumerate(passages)
    )
    messages = [
        {"role": "system", "content": SYSTEM_PROMPT.format(context=numbered)},
        *session[-6:],
        {"role": "user", "content": question},
    ]
    response = client.chat.completions.create(
        model=MODEL, messages=messages, temperature=0.2
    )
    reply = response.choices[0].message.content or ""
    session.append({"role": "user", "content": question})
    session.append({"role": "assistant", "content": reply})
    return reply


def main() -> None:
    documents = load_documents(CORPUS_DIR)
    if not documents:
        print(f"No .txt files found in {CORPUS_DIR}")
        return
    chunks = chunk_documents(documents)
    print(f"Loaded {len(documents)} documents into {len(chunks)} chunks.")
    store = VectorStore(client, chunks)
    session: list[dict] = []
    while True:
        question = input("Question: ").strip()
        if not question or question.lower() in {"quit", "exit"}:
            break
        print(answer(store, session, question), "\n")


if __name__ == "__main__":
    main()
```

### 3.2 Line-by-line explanation

- `load_documents` — reads every `.txt` under `CORPUS_DIR`. For PDF, DOCX, or HTML, swap this function for a loader (`pypdf`, `unstructured`); the rest of the pipeline is unchanged.
- `RecursiveCharacterTextSplitter` — splits on paragraph breaks first, then lines, then sentences, then words. This keeps chunks semantically coherent. `chunk_overlap=120` repeats a little text across boundaries so an answer straddling a split is still retrievable.
- `chunk_size=800` — roughly 500–600 tokens. Too small and you lose context; too large and you waste prompt budget and dilute relevance.
- `embed` — sends texts to the embedding model and returns an `(n, dim)` float32 array. `faiss.normalize_L2` scales every vector to unit length, so inner-product search becomes cosine similarity.
- `IndexFlatIP` — exact (brute-force) inner-product search. Fine up to roughly a few hundred thousand chunks; switch to an approximate index only if you measure a problem.
- `search` — embeds the query, retrieves the top `k`, and **drops hits below `MIN_SCORE`**. This is the empty-retrieval guard: weak hits are discarded rather than fed to the model as if they were relevant.
- `SYSTEM_PROMPT` — the grounding contract. It names the only permitted source, prescribes an exact abstain sentence, and forbids guessing.
- `if not passages:` — if nothing clears the floor, the function returns the abstain message **without calling the model at all**. This is the cheapest and most reliable hallucination prevention available.
- `*session[-6:]` — carries the last six messages of history, capped so input growth stays bounded.
- `temperature=0.2` — low, because grounded answering rewards faithfulness over variety.

### 3.3 Failure mode: hallucination on empty retrieval

**Symptom:** the bot confidently answers a question that has no support in the corpus. **Cause:** retrieval always returns *something* — a top-k search cannot return nothing — so an irrelevant chunk is passed as context and the model paraphrases it. **Fix (already in the code):** a similarity floor plus an early return before the model call. Tune `MIN_SCORE` on a labeled set of answerable and unanswerable questions; the threshold is **illustrative** and will differ per embedding model and corpus.

### 3.4 The one-parameter model swap

Change `LLM_MODEL` (and the three backend env vars). If you also swap the embedding model, you must **re-embed the whole corpus** — vectors from different embedding models are not comparable. Clear your index and rebuild.

## 4. Pattern 3 — Tool-Using Customer-Support Chatbot

### 4.1 Complete code

```python
# pattern3_support.py
import json
import os
from openai import OpenAI

BASE_URL = os.environ.get("LLM_BASE_URL", "http://localhost:11434/v1")
API_KEY = os.environ.get("LLM_API_KEY", "ollama")
MODEL = os.environ.get("LLM_MODEL", "qwen2.5:7b-instruct-q4_K_M")  # PLACEHOLDER

REFUND_LIMIT_USD = 50.00   # policy constant — illustrative
MAX_TOOL_STEPS = 5

client = OpenAI(base_url=BASE_URL, api_key=API_KEY)

ORDERS = {
    "A-1001": {"status": "delivered", "total": 42.00, "refunded": False},
    "A-1002": {"status": "delivered", "total": 180.00, "refunded": False},
    "A-1003": {"status": "in_transit", "total": 25.00, "refunded": False},
}

TOOLS = [
    {
        "type": "function",
        "function": {
            "name": "lookup_order",
            "description": "Look up an order by its order ID.",
            "parameters": {
                "type": "object",
                "properties": {
                    "order_id": {"type": "string", "description": "e.g. A-1001"}
                },
                "required": ["order_id"],
            },
        },
    },
    {
        "type": "function",
        "function": {
            "name": "issue_refund",
            "description": (
                "Issue a refund for an order. Only permitted for delivered "
                "orders totaling under $50 that have not already been refunded."
            ),
            "parameters": {
                "type": "object",
                "properties": {
                    "order_id": {"type": "string"},
                    "reason": {"type": "string"},
                },
                "required": ["order_id", "reason"],
            },
        },
    },
]


def execute_tool(name: str, args: dict) -> dict:
    if name == "lookup_order":
        order = ORDERS.get(args.get("order_id", ""))
        if order is None:
            return {"error": "order_not_found"}
        return {"order_id": args["order_id"], **order}

    if name == "issue_refund":
        order_id = args.get("order_id", "")
        order = ORDERS.get(order_id)
        if order is None:
            return {"error": "order_not_found"}
        if order["refunded"]:
            return {"error": "already_refunded"}
        if order["status"] != "delivered":
            return {"error": "not_delivered"}
        if order["total"] > REFUND_LIMIT_USD:
            return {"error": "over_refund_limit", "limit": REFUND_LIMIT_USD}
        order["refunded"] = True
        return {"ok": True, "order_id": order_id, "amount": order["total"]}

    return {"error": "unknown_tool", "name": name}


SYSTEM_PROMPT = """You are a customer-support agent.
Use the provided tools to look up orders and issue refunds.
Never promise a refund before issue_refund returns ok: true.
If a tool returns an error, tell the customer plainly what happened and
explain the next step. Escalate anything you cannot resolve.
"""


def run_turn(session: list[dict], user_message: str) -> str:
    session.append({"role": "user", "content": user_message})

    for _ in range(MAX_TOOL_STEPS):
        response = client.chat.completions.create(
            model=MODEL,
            messages=[{"role": "system", "content": SYSTEM_PROMPT}, *session],
            tools=TOOLS,
            tool_choice="auto",
            temperature=0.1,
        )
        message = response.choices[0].message

        if not message.tool_calls:
            reply = message.content or ""
            session.append({"role": "assistant", "content": reply})
            return reply

        session.append(message)
        for call in message.tool_calls:
            try:
                args = json.loads(call.function.arguments or "{}")
            except json.JSONDecodeError:
                args = {}
            result = execute_tool(call.function.name, args)
            session.append(
                {
                    "role": "tool",
                    "tool_call_id": call.id,
                    "content": json.dumps(result),
                }
            )

    fallback = "I couldn't resolve this automatically. Let me transfer you to a human agent."
    session.append({"role": "assistant", "content": fallback})
    return fallback


def main() -> None:
    session: list[dict] = []
    print("Support bot ready. Type 'quit' to exit.\n")
    while True:
        text = input("Customer: ").strip()
        if not text or text.lower() in {"quit", "exit"}:
            break
        print("Agent:", run_turn(session, text), "\n")


if __name__ == "__main__":
    main()
```

### 4.2 Line-by-line explanation

- `ORDERS` — a mock backend. In production this is your order service; the tool functions are the only place that touches it.
- `TOOLS` — JSON schemas the model uses to decide *which* function to call and *what arguments* to pass. The `description` field is load-bearing: it is prompt text, and vague descriptions produce bad calls.
- `REFUND_LIMIT_USD` — a **policy constant enforced in code**, not in the prompt. The prompt also mentions it, but the prompt is not the guardrail.
- `execute_tool` — validates every argument before acting and returns structured errors (`order_not_found`, `not_delivered`, `over_refund_limit`) rather than raising. Structured errors let the model explain the problem to the customer instead of crashing the turn.
- `if order["total"] > REFUND_LIMIT_USD` — the **policy-adherence guardrail**. Even if the model attempts an over-limit refund, the tool refuses. This is defense in depth: prompt *and* code.
- `tool_choice="auto"` — the model decides whether to call a tool or answer directly.
- `temperature=0.1` — near-deterministic, appropriate for policy-bound work.
- `for _ in range(MAX_TOOL_STEPS)` — a hard cap on the agent loop. Without it, a confused model can call tools forever.
- `session.append(message)` — appends the assistant's tool-call message so the model can see its own request on the next iteration.
- `{"role": "tool", "tool_call_id": call.id, "content": json.dumps(result)}` — the tool result must be tagged with the matching `call.id`; that is how the model links the answer to the request.
- `if not message.tool_calls:` — no tool requested means the model is ready to reply. Return and stop.
- The `fallback` — a visible degradation after the step cap, not a silent hang.

### 4.3 Failure mode: unauthorized commitment

**Symptom:** the agent tells a customer "you'll get a refund" and no refund is issued. **Cause:** the model narrates an intent it never executed. **Fix (in the code):** the system prompt forbids promising before `ok: true`, and the tool returns `ok` only after mutating state. Keep the server-side policy check even when the prompt looks correct — prompts are advisory, code is enforcement.

### 4.4 Simplification note

This snippet does **not** include retries, request timeouts, authentication on the tool layer, idempotency keys on `issue_refund`, or audit logging. A production version needs all five. `issue_refund` in particular should be idempotent — a retried tool call must not double-refund.

### 4.5 The one-parameter model swap

Change `LLM_MODEL`. Note that **tool-calling reliability is the most model-sensitive capability** in this playbook: a model that chats well may emit malformed JSON arguments. Re-test the tool loop after any model change, and prefer models with published tool-use benchmarks.

## 5. Model Swapping and Backend Selection

All three patterns read the same three environment variables. Switching backends is a configuration change, never a code change.

| Backend | `LLM_BASE_URL` | `LLM_API_KEY` | Notes |
|---|---|---|---|
| Ollama | `http://localhost:11434/v1` | `ollama` (any value) | Easiest local path; manages model pulls |
| llama.cpp server | `http://localhost:8080/v1` | `llamacpp` (any value) | Finer control over context size and quantization |
| OpenAI-compatible cloud | `https://api.openai.com/v1` or vendor URL | `<YOUR_API_KEY>` | Same call signature |

A one-line helper makes the switch explicit in code:

```python
BACKENDS = {
    "ollama":   {"base_url": "http://localhost:11434/v1", "api_key": "ollama"},
    "llamacpp": {"base_url": "http://localhost:8080/v1",   "api_key": "llamacpp"},
    "cloud":    {"base_url": "https://api.openai.com/v1",
                 "api_key": os.environ["LLM_API_KEY"]},
}

cfg = BACKENDS[os.environ.get("LLM_BACKEND", "ollama")]
client = OpenAI(**cfg)
```

Two caveats. **Embedding endpoints differ between backends** — confirm your chosen embedding model is served at the same `base_url`. And **tool-calling support varies**: if a backend silently ignores `tools`, the support pattern will degrade into plain chat rather than erroring, so verify one tool call end to end after switching.

## 6. Quantization Decision Rule and Hardware-Sizing Table

### 6.1 Quantization decision rule

1. **Establish the memory budget.** `budget = available_RAM − OS_and_other_apps − KV_cache_reserve − 25% headroom`. For CPU workstations, use total system RAM; for GPUs, use VRAM.
2. **Estimate KV cache.** Roughly `2 × layers × kv_heads × head_dim × context_tokens × bytes_per_element`. It grows linearly with context length and is what actually exhausts memory at long contexts.
3. **Pick the largest model that fits at Q4_K_M.** Q4_K_M is the default sweet spot: large quality retention, roughly 4.5 bits per parameter.
4. **Step up to Q5_K_M or Q6_K only if the model still fits with headroom** *and* the Artifact 6 evaluation shows a measurable gain.
5. **Never drop below Q4 for instruction-following or tool-calling work.** Q3 and below measurably degrade schema adherence and reasoning; the throughput gain is not worth the failure rate.
6. **Evaluate at the exact level you will deploy.** Scores do not transfer across quantization levels.

### 6.2 Hardware-sizing table

All figures are **projected** estimates for Q4_K_M with 8k context, single request, no batching. Verify on your own hardware.

| Chatbot type | Model class | Quantization | Weights | Working RAM (incl. KV) | Throughput tier (CPU, 1 request) |
|---|---|---|---|---|---|
| RAG | 4B | Q4_K_M | ~2.5 GB | 4–6 GB | 15–30 tokens/s |
| Open-ended conversational | 7–9B | Q4_K_M | ~5 GB | 8–10 GB | 8–15 tokens/s |
| Customer support | 8–9B | Q4_K_M | ~5 GB | 8–10 GB | 8–15 tokens/s |
| Code assistant | 7–14B | Q4_K_M | ~5–9 GB | 10–16 GB | 5–12 tokens/s |
| Edge / on-device | 1–4B | Q4_K_M | ~0.7–2.5 GB | 2–4 GB | 20–40 tokens/s |

On a GPU with several hundred GB/s of memory bandwidth, multiply the CPU throughput tier by roughly 3–6× for a single request. CPU throughput is **memory-bandwidth bound**, not compute bound, so a faster CPU rarely helps.

## 7. Troubleshooting Table

| Symptom | Likely cause | Fix |
|---|---|---|
| `Connection refused` on first call | Backend not running, or wrong port | Start Ollama/llama-server; confirm `LLM_BASE_URL` includes `/v1` |
| `model not found` | Model name mismatch | Run `ollama list` and copy the exact tag, including the quantization suffix |
| First token takes 20–60 s, then streams fast | Long prompt prefill on CPU | Shorten the system prompt or retrieved context; reduce `k` |
| Output cuts off mid-sentence | `max_tokens` too low | Raise `max_tokens` in the request |
| `IndexError: list index out of range` on stream | Accessing `chunk.choices[0]` on the usage chunk | Add `if not chunk.choices: continue` (as in Pattern 1) |
| RAG answers confidently but wrongly | Retrieval returned an irrelevant chunk | Raise `MIN_SCORE`; add an unanswerable-question test slice |
| RAG always says "I don't have information" | `MIN_SCORE` too high, or embeddings mismatched | Lower the floor; confirm the index was built with the **same** embedding model |
| Vector search returns nonsense | Corpus re-embedded with a different model | Delete the index and re-embed everything with one model |
| `JSONDecodeError` from `call.function.arguments` | Model emitted malformed arguments | Already guarded with `try/except`; use a stronger model or lower temperature |
| Tool call loops until step cap | Tool returns an unhelpful error the model retries | Return a specific, actionable error string; mention the policy limit in the prompt |
| Out-of-memory mid-conversation | KV cache growth at long context | Cap history (`session[-6:]`), shorten context, or reduce `k` |
| Refund issued twice | Non-idempotent tool on retry | Add an idempotency key and check `order["refunded"]` before acting |
| Streaming prints nothing, then all text at once | Proxy buffering the response | Disable response buffering on the proxy; verify against a direct local call |

## 8. References

**SDK and API documentation**

- OpenAI. *OpenAI Python SDK Documentation.* https://github.com/openai/openai-python — accessed 2026-12-20.
- OpenAI. *Chat Completions API Reference.* https://platform.openai.com/docs/api-reference/chat — accessed 2026-12-20.
- OpenAI. *Function Calling Guide.* https://platform.openai.com/docs/guides/function-calling — accessed 2026-12-20.
- OpenAI. *Embeddings API Reference.* https://platform.openai.com/docs/api-reference/embeddings — accessed 2026-12-20.

**Local runtimes**

- Ollama. *Ollama Documentation.* https://ollama.com/ — accessed 2026-12-20.
- Ollama. *OpenAI Compatibility.* https://github.com/ollama/ollama/blob/main/docs/openai.md — accessed 2026-12-20.
- ggml-org. *llama.cpp: LLM inference in C/C++.* https://github.com/ggml-org/llama.cpp — accessed 2026-12-20.
- ggml-org. *llama.cpp Server Documentation.* https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md — accessed 2026-12-20.

**Framework documentation**

- LangChain. *Text Splitters Documentation.* https://python.langchain.com/docs/modules/data_connection/document_transformers/ — accessed 2026-12-20.
- LangChain. *Retrieval and RAG Tutorial.* https://python.langchain.com/docs/tutorials/rag/ — accessed 2026-12-20.
- Meta. *FAISS: A Library for Efficient Similarity Search.* https://github.com/facebookresearch/faiss — accessed 2026-12-20.
- FAISS. *IndexFlatIP and Normalization Guide.* https://github.com/facebookresearch/faiss/wiki — accessed 2026-12-20.

**Quantization and model cards**

- Dettmers, T., Lewis, M., Belkada, Y., & Zettlemoyer, L. *LLM.int8(): 8-bit Matrix Multiplication for Transformers at Scale.* NeurIPS 2022. https://arxiv.org/abs/2208.07339 — accessed 2026-12-20.
- Frantar, E., Ashkboos, S., Hoefler, T., & Alistarh, D. *GPTQ: Accurate Post-Training Quantization for Generative Pre-trained Transformers.* ICLR 2023. https://arxiv.org/abs/2210.17323 — accessed 2026-12-20.
- Lin, J., Tang, J., Tang, H., et al. *AWQ: Activation-aware Weight Quantization for LLM Compression and Acceleration.* https://arxiv.org/abs/2306.00978 — accessed 2026-12-20.
- Qwen Team. *Qwen Model Cards.* https://qwenlm.github.io/ — accessed 2026-12-20.
- Meta AI. *Llama Model Cards.* https://www.llama.com/ — accessed 2026-12-20.
- Google DeepMind. *Gemma Model Cards.* https://ai.google.dev/gemma — accessed 2026-12-20.
