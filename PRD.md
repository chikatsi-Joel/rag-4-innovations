# PRD — "RAG, the 4 Innovations" Single-Page Teaching App

**Owner:** Jim Liew · AI Finance, Lecture 9 **Build target:** Claude Code, end-to-end from this file. **One-line goal:** A single, self-contained web page that (a) teaches and reviews every concept in the Lecture 9 deck, (b) lets the user paste their own Anthropic API key and upload a document to run a **real, working** RAG pipeline with all four innovations — context notes, hybrid search, reranking, grounding \+ citations — visibly stage by stage, and (c) shows the commented **Python** reference code for each stage, ending with an Optional Materials appendix (hierarchical RAG \+ advanced topics).

This is the complete spec. Build it without asking follow-up questions; pick sensible defaults where unspecified and note them in the README. **The page must actually run** — not mock data, not placeholders.

---

## 0\. What changed in this revision (read first)

1. **Self-contained.** Default deliverable is a **single `index.html`** that runs by opening it in a browser (or `python -m http.server`). No build step, no Node server, no proxy required.  
2. **API key lives in the page.** A clearly labeled field where the user pastes their Anthropic key. Browser calls go directly to the Anthropic API using the `anthropic-dangerous-direct-browser-access: true` header. Key is kept in memory (and optionally `sessionStorage`), never hard-coded, never committed.  
3. **Show the Python.** Every core pipeline stage must display a **fully commented Python reference snippet** in the page, each with a copy button. The JS is what runs live; the Python is the canonical teaching reference.  
4. **Cover all teaching** from the deck (sections A–G below) — nothing dropped.  
5. **Optional Materials appendix** at the very end: **hierarchical RAG** plus more advanced topics, each with a short commented Python sketch.

---

## 1\. What this app must prove (the teaching spine)

The deck makes one claim and four sub-claims. The app must make all five **interactive and verifiable**, not just described:

1. **One-sentence idea.** A regular AI answers from memory; a RAG system answers only from the file in front of it.  
2. **Innovation 1 — Context Notes (Contextual Retrieval, Anthropic 2024).** Don't slice rules in half; attach a one-line context to every chunk so it can't be read out of context. Reference figure: \~−35% retrieval errors.  
3. **Innovation 2 — Hybrid Search.** Semantic search misses exact codes like "1099-INT"; run keyword search in parallel and merge. Reference: \~−49% cumulative.  
4. **Innovation 3 — Reranking.** Models read in a U-shape ("lost in the middle," Liu et al. 2024); a second, smarter pass re-reads the stack and puts the single best passage at position 1\. Reference: \~−67% cumulative.  
5. **Innovation 4 — Grounding \+ Citations.** Three rules \+ an automatic check: answer only from provided pages, cite every claim with a real tag, refuse if the answer isn't there. A citation that doesn't resolve to a retrieved chunk is blocked before the user sees it. Reference: ≥80% refusal on out-of-scope questions.

**Acceptance test:** a non-technical executive reads the page top to bottom and understands all of the above; a developer pastes a key, uploads a credit/BSA/AML/wire policy, asks a question, watches each innovation fire, clicks citations that resolve to real text, and watches the system refuse a question the document can't answer.

---

## 2\. Architecture — self-contained, functional, no server

**Single file: `index.html`** containing markup, CSS, and JS. Heavy compute runs **client-side**; the only network calls are to the Anthropic API (with the user's key) and to public CDNs for libraries/models.

/rag-4-innovations

  index.html      \# the entire app: teaching \+ live demo \+ Python reference \+ appendix

  README.md       \# setup, how it works, sample questions, citations

  /samples        \# optional: a couple of fictional .txt/.pdf policies to try

**Libraries (load from CDN; no install):**

- `@xenova/transformers` (transformers.js) — **client-side embeddings** with `Xenova/all-MiniLM-L6-v2`. Cached in IndexedDB after first load.  
- `pdfjs-dist` — parse uploaded PDFs in the browser.  
- `mammoth` — parse uploaded `.docx`.  
- A small chart (Chart.js or hand-rolled SVG) for the stacking chart.

**Anthropic calls (direct from browser):**

// All Claude calls go through this one wrapper.

async function callClaude({ system, messages, max\_tokens \= 1024 }) {

  const res \= await fetch("https://api.anthropic.com/v1/messages", {

    method: "POST",

    headers: {

      "content-type": "application/json",

      "x-api-key": APP.apiKey,                       // pasted by the user, in memory

      "anthropic-version": "2023-06-01",

      "anthropic-dangerous-direct-browser-access": "true",

    },

    body: JSON.stringify({ model: APP.model, max\_tokens, system, messages }),

  });

  if (\!res.ok) throw new Error(\`Anthropic ${res.status}: ${await res.text()}\`);

  const data \= await res.json();

  // Never assume index 0 — concatenate all text blocks.

  return data.content.filter(b \=\> b.type \=== "text").map(b \=\> b.text).join("\\n");

}

- **Model:** default `claude-sonnet-4-20250514` (expose a small dropdown/field so it can be changed). `max_tokens: 1024`.  
- **Security note in UI:** the key stays in the browser and is sent only to `api.anthropic.com`. Provide a link to the Anthropic Console to obtain a key. Offer a "clear key" button.

Optional (document in README, do not build by default): a tiny Python FastAPI proxy (`server.py`) that holds the key server-side for production. The default app needs no server.

**Which work is local vs. Claude:**

- Local (free, no key): chunking, embeddings, BM25, RRF fusion, citation verification, all teaching content, all retrieval-only demos.  
- Claude (needs key): context-note generation (Innovation 1), the LLM reranker (Innovation 3), and the final grounded answer (Innovation 4).

**Graceful degradation (required for "actually works"):**

- If transformers.js or the model fails to load (offline/CDN blocked): fall back to a **pure-JS TF-IDF cosine** for semantic similarity and show a small banner ("semantic model unavailable — using lexical approximation"). The pipeline must still run.  
- If no API key is set: retrieval-only demos still run locally; stages that need Claude show a clear "needs API key" state instead of failing.

---

## 3\. Page layout (single scroll, sticky section nav)

### Section 0 — Connect to Claude (top, always visible)

- Password-type input: **"Paste your Anthropic API key."** Save / Clear buttons. Status dot (connected / not set / error).  
- Model field defaulting to `claude-sonnet-4-20250514`.  
- One-line privacy note (key stays in browser; sent only to Anthropic).

### Section A — Hero / one-sentence idea

- Title: "RAG — the 4 innovations that made it work."  
- Two contrast cards: **Answers from memory** (✗ unverifiable) vs **Answers from the file in front of it** (✓ verifiable, cited).  
- Brand: Heritage Blue `#002D72`, Spirit Blue `#68ACE5`, Gold `#F1C400`, Teal `#009B77`. Georgia headlines, Tahoma/system body. No JHU name or logo. Footer "AI Finance | Lecture 9 | Jim Liew".

### Section B — "One question, four steps"

4-step strip mirroring deck slide 4: read question → search policy → find rule → answer \+ cite. Worked example: "What's the max DTI for a jumbo mortgage? → 38% \[CRED-02\]".

### Section C — The 4 innovations (core teaching)

Four blocks, each in the deck's **What breaks → The fix → The result** structure, each with a **mini live demo** runnable against the built-in sample (retrieval-only demos run with no key):

1. **Context Notes** — rule split across two chunks ("Loans above $750,000" / "require two signatures"); toggle on to see the one-line note prepended and the answer correct. Cite Anthropic Contextual Retrieval 2024\. Chip: −35%.  
2. **Hybrid Search** — query "rules for Form 1099-INT"; show semantic-only missing the exact-code paragraph, then keyword+fusion surfacing it. Chip: −49%.  
3. **Reranking** — 10 chunks with the right one at position 6; visualize the U-curve; turn reranking on, best chunk jumps to \#1. Cite Liu et al., "Lost in the Middle," TACL 2024\. Chip: −67%.  
4. **Grounding \+ Citations** — a confident answer citing a non-existent "FFIEC Manual, Section 4.2"; turn the contract on, watch the verifier block the fabricated cite and force a real citation or refusal. Chip: ≥80% refusal.

**Each block also shows its commented Python snippet** (see §6).

### Section D — Live RAG playground (the main event)

- **Upload zone:** `.pdf`, `.txt`, `.md`, `.docx` → parsed to text (see §5). Show page/word count. Plus a "Load sample policy" button.  
- **Ask box:** free text.  
- **Ablation toggles (4 switches):** Context Notes, Hybrid Search, Reranking, Grounding. Default all ON. Toggling re-runs and updates the pipeline view \+ stacking chart live.  
- **Pipeline view (all bells and whistles, real intermediate data):**  
  1. **Chunk \+ context notes** — 2–3 sample chunks with their generated one-line note.  
  2. **Retrieve** — three columns: top semantic hits / top BM25 hits / fused list, with scores.  
  3. **Rerank** — before/after ordering with scores; highlight the chunk moved to \#1.  
  4. **Generate (grounded)** — final answer with inline clickable `[C-07]` tags that scroll to / highlight the source chunk; a "citations verified ✓" or "blocked ✗" badge; verbatim refusal if unanswerable.  
- **Source panel:** retrieved chunks with stable IDs and original text, so every citation is checkable by eye.

### Section E — "Stack the fixes, watch errors fall"

Live chart reproducing deck slide 13: Plain RAG 5.7% → \+Context 3.7% → \+Hybrid 2.9% → \+Rerank 1.9% miss-rate. Wire to the ablation toggles; label clearly as **published benchmark figures**, not measured on the user's doc. Sources: Anthropic Contextual Retrieval 2024; Liu et al., TACL 2024\.

### Section F — Five things to remember

The five takeaways from deck slide 14, as a clean recap list.

### Section G — Glossary / concept index

Short definitions so the page truly reviews all concepts: RAG, chunk, embedding, semantic vs keyword search, BM25, Reciprocal Rank Fusion, contextual retrieval, cross-encoder reranker, lost-in-the-middle / U-curve, grounding contract, citation verification, hallucinated citation, refusal, SAR/FinCEN, CTR, DTI, jumbo mortgage, 1099-INT. **Every term used anywhere on the page must appear here.**

### Section H — Optional Materials (advanced) — at the very end

See §7. Hierarchical RAG plus more advanced topics, each with a short commented Python sketch. Visually set apart (e.g., "Optional / Advanced" banner) so the core teaching stays uncluttered.

---

## 4\. Pipeline behavior (exact) — implement in JS, mirror in Python

Each innovation independently switchable (ablation). Stable chunk IDs `C-01`, `C-02`, …

### 4.1 Chunking \+ Innovation 1: Context Notes

- Split into \~300–500 token chunks, \~15% overlap, on sentence/paragraph boundaries (never mid-sentence). Keep char offsets \+ page number back to source.  
- For each chunk, get a **one-line situating note** from Claude. **Batch all chunks into one Claude call** that returns JSON `[{i, note}]` (cheaper/faster than one call per chunk). Index/embedding text \= `note + "\n" + chunkText`; keep raw chunk for display/citation.  
- Toggle OFF → index the raw chunk only (so retrieval visibly degrades).

### 4.2 Innovation 2: Hybrid Search

- **Semantic:** embed index-texts \+ query (MiniLM, normalized); cosine; top K=20.  
- **Keyword:** BM25 over the same chunks; top K=20.  
- **Fuse:** Reciprocal Rank Fusion (`score = Σ 1/(k + rank)`, k≈60). Expose all three lists to the UI.  
- Toggle OFF → semantic only.

### 4.3 Innovation 3: Reranking

- Candidates \= fused top \~8 (preserve a non-ideal order when reranking is OFF so the U-curve point lands).  
- **Primary reranker \= LLM:** one Claude call scoring each candidate 0–10 for direct relevance (returns JSON `[{i, score}]`); sort desc; top N=5 to generation, best at position 1\. (This needs only the user's key — no extra model download.)  
- Show before/after positions and the moved chunk.  
- Toggle OFF → pass fused order straight through (illustrates lost-in-the-middle).  
- *(Python reference also shows the classic cross-encoder `ms-marco-MiniLM-L-6-v2` approach as Option A.)*

### 4.4 Innovation 4: Grounding \+ Citations

- System prompt \= the **grounding contract**, verbatim:  
  1. Answer ONLY using the provided chunks.  
  2. Cite every factual claim with a tag in brackets matching a provided chunk ID, e.g. `[C-07]`.  
  3. If the answer isn't in the chunks, reply exactly: `"I don't have that in the provided document."` — never guess.  
- **Citation verifier (JS):** extract every `[C-xx]`; if any tag isn't in the set of chunk IDs actually sent, mark **blocked**, hide the raw answer, re-ask once with stricter instruction, then refuse.  
- **Out-of-scope guard:** if the top rerank score is below threshold, short-circuit to the refusal string (don't call generation) — drives the ≥80% refusal behavior.  
- Toggle OFF → free-form answer, no contract, no verification, clearly labeled "unsafe / demo-only" for contrast.

---

## 5\. Document parsing

- `.txt` / `.md`: read directly.  
- `.pdf`: `pdfjs-dist` in the browser; concatenate page text; keep page numbers in chunk metadata so citations can show "p. N".  
- `.docx`: `mammoth` → text.  
- Cap very large docs (\~60k tokens) for the demo; if larger, take the first N tokens and warn.  
- Ship a **fictional sample policy** (built into the page and/or `/samples`) containing: the "$750,000 / two signatures" rule, "jumbo DTI max 38% \[CRED-02\]", a "1099-INT" paragraph, an IRA gold-coin eligibility paragraph, and a SAR/wire paragraph, so every demo works with zero upload. Original and fictional — do not reproduce real copyrighted policy text.

---

## 6\. Python reference code (must be shown in the page)

For **each** core stage, render a commented Python snippet in a styled code card with a **copy button**. The JS runs live; these are the canonical teaching reference. Required snippets:

1. **`chunking_context.py`** — sentence-aware chunking \+ batched Claude context notes (Innovation 1), using the official `anthropic` SDK.  
2. **`hybrid_search.py`** — `sentence-transformers` embeddings \+ `rank_bm25` BM25 \+ Reciprocal Rank Fusion (Innovation 2).  
3. **`rerank.py`** — Option A: `CrossEncoder("cross-encoder/ms-marco-MiniLM-L-6-v2")`; Option B: LLM-as-reranker via the `anthropic` SDK (what the web app uses) (Innovation 3).  
4. **`grounding.py`** — grounding-contract system prompt \+ grounded `messages.create` call \+ regex citation verifier that blocks unverifiable tags (Innovation 4).

Requirements for all snippets: heavy inline comments explaining *why*, runnable as written against the `anthropic` SDK (reads `ANTHROPIC_API_KEY` from env), and self-consistent across snippets (shared function names like `split_into_chunks`, `hybrid_search`). Include a short `requirements.txt` block: `anthropic`, `sentence-transformers`, `rank-bm25`, `numpy`, `pypdf`, `python-docx`.

---

## 7\. Optional Materials — advanced topics (end of page)

Set apart under an "Optional / Advanced" banner. For each topic: a 2–4 sentence plain-English explanation tied back to the banking use case, plus a short **commented Python sketch**. Lead with hierarchical RAG.

1. **Hierarchical RAG (lead topic).**  
   - *Parent-document / small-to-big:* index small "child" chunks for precise matching, but feed the larger parent **section** to the model for full context. Solves the precision-vs-context tradeoff for long, structured policies (Title → Section → Subsection).  
   - *Summary tree (RAPTOR-style, Sarthi et al. 2024):* recursively cluster \+ summarize chunks into a tree; retrieve across summary levels so one query hits both fine detail and high-level gist.  
   - Python sketch: build a `{parent_id -> [child chunks]}` hierarchy, retrieve children with `hybrid_search`, then expand hits to their parent sections before answering.  
2. **Semantic / structure-aware chunking** — split on meaning shifts or document structure (headings, clauses) instead of fixed token windows.  
3. **Query transformation** — **HyDE** (generate a hypothetical answer, embed *that* to retrieve) and **multi-query / decomposition** (rewrite one question into several, retrieve for each, merge).  
4. **Multi-vector & late interaction** — **ColBERT**\-style token-level embeddings for finer matching than a single pooled vector.  
5. **GraphRAG** — build an entity/relationship graph from the corpus; retrieve subgraphs for multi-hop questions (e.g., "which approvals chain applies to a $2M jumbo to a related party?").  
6. **Agentic RAG** — a tool-using loop that decides when to retrieve, reformulates, and verifies before answering (ties back to Lectures 7–8).  
7. **Evaluation** — **RAGAS**\-style metrics: faithfulness, answer relevance, context precision/recall; build a small gold set of policy Q\&A and measure.  
8. **Guardrails & PII** — input/output filtering, PII redaction before sending to the model, and audit logging — essential in regulated banking deployments (ties to Lecture 10).  
9. **Domain-tuned embeddings & cost/latency** — fine-tuning or swapping embedding models for finance text; prompt caching, batching, and chunk-budget tuning to control cost.

Each topic must include the relevant academic/source citation where one exists (RAPTOR 2024; ColBERT; GraphRAG; HyDE/Gao et al. 2022; RAGAS).

---

## 8\. UX / visual requirements

- One page, smooth scroll, sticky section nav. Responsive to laptop width; graceful on tablet.  
- Brand palette and fonts as in §3A. Generous whitespace; **no** AI-slop accent lines under headings; **no** full-width colored bars.  
- Every pipeline stage shows **real data**, not mock text.  
- Clickable citations highlight their source chunk. Refusals/blocked citations are visually distinct (amber/red); correct grounded answers in teal/green.  
- Loading states for: model download (first run), context-note generation, rerank, generation.  
- Code cards: monospace, syntax-tinted, copy button, filename label.  
- Keyboard accessible; sufficient contrast (light on dark, dark on light only).

---

## 9\. Performance, cost, error handling

- Embeddings/BM25/fusion/verification are local → free. Claude calls: 1 batched call for context notes per processed doc, 1 rerank call per question, 1 generation call per question.  
- Cache embeddings \+ notes per document hash in memory so toggling innovations doesn't recompute everything.  
- Errors: missing/invalid key → clear banner; Anthropic non-200 → show status \+ retry, never crash; parse failure → explain and keep samples available; model-load failure → TF-IDF fallback banner. Wrap all `fetch`/parse/model calls in try/catch.

---

## 10\. README.md (generate it)

What the app teaches; the four innovations and where each lives in the code; setup (open `index.html` or `python -m http.server`, paste key in the UI); how the in-browser key \+ direct API access works (and the optional FastAPI proxy for production); model-download note; built-in sample \+ sample questions ("max DTI for a jumbo mortgage?", "signatures for a $2M loan?", "rules for Form 1099-INT?", "gold coins in an IRA?", plus one out-of-scope question to trigger refusal); the Python reference files; and citations (Anthropic Contextual Retrieval 2024; Liu et al., "Lost in the Middle," TACL 2024; RAPTOR 2024; HyDE 2022; GraphRAG; ColBERT; RAGAS).

---

## 11\. Definition of done

- [ ] Opening `index.html` (no build, no server) loads the page and all sections A–H render.  
- [ ] API-key field accepts a key, persists for the session, and a "clear key" button works; privacy note shown.  
- [ ] Page reads coherently for a non-technical executive top to bottom.  
- [ ] Each Section-C mini-demo runs against the built-in sample and visibly changes behavior when toggled (retrieval-only demos work with no key).  
- [ ] Playground accepts a real PDF/TXT/MD/DOCX upload and runs the full pipeline live with a pasted key.  
- [ ] Pipeline view shows real intermediate output for all four stages (notes, semantic vs BM25 vs fused, rerank before/after, grounded answer with clickable citations).  
- [ ] Citation verifier blocks any tag not in the retrieved set; out-of-scope questions return the exact refusal string.  
- [ ] Ablation toggles drive both the pipeline view and the Section-E stacking chart.  
- [ ] Commented Python reference snippet shown (with copy button) for all four core stages.  
- [ ] Optional Materials appendix present at the end, hierarchical RAG first, each topic with a commented Python sketch and citation.  
- [ ] Graceful degradation: TF-IDF fallback when the embedding model can't load; clear "needs key" states when no key.  
- [ ] Glossary covers every term used on the page.  
- [ ] No real copyrighted policy text bundled; samples are original and fictional.

**Build it all out. Do not stop until every box in §11 is checked.**  
