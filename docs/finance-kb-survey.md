# Finance knowledge base for agents: survey and best-shot design

**Recommendation:** do not start with a vector RAG over 500–1000 page books. Start from this repo’s compiled-wiki pattern, then add three missing pieces: **EPUB-first chapter ingest** (PDF only as fallback for papers and broken books), finance-specific page types (strategy cards, claims, pitfalls), and a search layer (`rg` first, `qmd` when the vault outgrows `index.md`). Keep raw chapters as an immutable quote-check layer. Put GraphRAG / LightRAG / RAPTOR on the shelf unless a pilot shows the wiki cannot answer multi-source synthesis.

This document is the survey behind that recommendation: how coding agents actually retrieve knowledge, what RAG variants are good at, whether `llm-wiki` fits, and a concrete first architecture for strategy design and testing.

## 1. What this KB is for

The consumer is a coding agent (Cursor, Codex, Claude Code) that must help **design, implement, and test trading / quant strategies**. That is not generic Q&A over book files.

Typical jobs:

- “Implement a volatility-targeted momentum book from these sources.”
- “What look-ahead, survivorship, and cost assumptions does this recipe require?”
- “Where do Lopez de Prado, Bailey, and our last backtest disagree on DSR?”
- “Turn this strategy card into code in *our* research stack, with the right tests.”

That changes the retrieval problem. The agent needs:

| Need | Why naive RAG fails |
|---|---|
| Exact identifiers (`Sharpe`, `DSR`, `VWAP`, `Kalman`, `ADF`) | Embeddings blur overloaded finance terms (`alpha`, `momentum`, `factor`) |
| Formulas, parameter ranges, universes, cost models | Chunk boundaries split equations from assumptions |
| Multi-source synthesis | Query-time RAG re-discovers links every session |
| Pitfalls that invalidate an implementation | The warning is often in a different chapter than the recipe |
| Citations a human can audit | Vector hits are hard to review; markdown + git diffs are not |
| Compounding: backtest results should update the KB | Stateless RAG throws that work away |

A 800-page textbook is roughly 300k–450k words (~400k–600k tokens). It will not fit in one compile pass or one context window. The unit of ingest has to be the **chapter**, not the book.

## 2. How agents actually consume knowledge

There are four retrieval styles in use today. They are not interchangeable.

### 2.1 Always-on files (AGENTS.md / Cursor rules / skills)

A short markdown file is injected every session. Excellent for *how to use the KB* and hard constraints (“never implement a signal that uses same-bar close”). Terrible as the knowledge store itself: an 800-page book cannot live in the system prompt.

**Use for:** schema, workflows, “consult the wiki before writing strategy code.”

### 2.2 File RAG / agentic search (what Cursor and Claude Code actually do)

The agent `find`s, `rg`s, and `read`s files. Claude Code tried local vector RAG and dropped it; agentic grep/glob search won on code. Cursor still builds a codebase embedding index, but agents primarily navigate with search + read.

This works when the corpus is:

- split into **small, named, greppable files**
- equipped with an **index / hubs / tags**
- written in the **vocabulary the agent will search for**

It fails when the corpus is a handful of giant book dumps. The agent either misses the chapter or burns the context window reading it.

**Use for:** the compiled wiki and chapter sources, once they are files of bounded size.

### 2.3 Classic vector RAG

Chunk → embed → top-k → generate. Still the right tool for *millions* of unstructured docs, support tickets, and “find the paragraph that mentions X” over a corpus nobody compiled.

Failure modes on finance books:

- A strategy is not a paragraph. It is a recipe plus constraints plus empirical caveats.
- Tables and equations degrade in naive PDF extraction (and in image-only EPUBs) and then get chunked worse.
- Retrieval returns similar *language*, not the *authoritative definition*.
- Nothing accumulates. The same five-source synthesis is paid for on every question.

Anthropic **contextual retrieval** (LLM-written chunk prefixes + BM25 + embeddings + rerank) is the best cheap upgrade to this family. It fixes orphan chunks; it does not compile a strategy card.

**Use for:** quote verification over chapter markdown, once the wiki has pointed the agent at the right source. Not as the primary store.

### 2.4 Compiled knowledge (LLM wiki / RAPTOR / GraphRAG)

Knowledge is structured **at ingest time**. At query time the agent navigates an already-linked artifact.

| Approach | What it compiles | Cost | Agent-native? |
|---|---|---|---|
| **LLM wiki** (this repo / Karpathy pattern) | Interlinked markdown pages, index, log | Moderate, incremental, human-auditable | Yes: files + `rg` |
| **RAPTOR** | Recursive cluster summaries (tree) | High index, opaque nodes | No: needs a retriever |
| **Microsoft GraphRAG** | Entity graph + Leiden community reports | Very high; painful incremental updates | No |
| **LightRAG** | Lighter entity/theme graph, incremental | Much cheaper than GraphRAG | No |
| **Hybrid wiki+RAG** (e.g. LLM-WIKI-RAG, MinerU Document Explorer) | Wiki + BM25/vector over sources | Medium | Yes if wiki stays files |

Karpathy’s bound is the important one: a curated `index.md` plus agentic reads holds to roughly **~100 sources / hundreds of pages**. Past that, add a local markdown search engine (`qmd`: BM25 + vectors + rerank, CLI + MCP). Do not jump to a graph database first.

Live-wiki operators who ran wiki *and* vector RAG side by side report a **query-type split**, not a scale cliff: topical / synthetic questions prefer the wiki; naked entity lookup sometimes prefers RAG. Strategy design is topical and synthetic.

## 3. Does this `llm-wiki` repo fit?

**Yes as the control plane. Not yet as a finance-book factory.**

What already matches the job:

- Separate live vault (`LLM_WIKI_ROOT`), not mixed into this harness repo
- Immutable `_sources/` plus compiled canonical pages
- Typed tags, stable IDs, wikilinks, backlinks, `index.md`, append-only `log.md`
- Skill-first workflow: the agent compiles; the CLI only does fragile operations
- Agentic search is the documented retrieval path (`find`, `rg`, then read)
- Review/validate/git checkpoints — necessary once pages become “facts” an agent will code from
- Page scaffold (`Summary`, `Key Points`, `Related`, `Sources`) is the right *shape* for concept pages

What does **not** fit 500–1000 page finance books or strategy implementation:

| Gap | Why it matters |
|---|---|
| Ingest is `.md` / `.txt` / `.tex` only | Books arrive as EPUB (sometimes PDF); papers as PDF / TeX |
| Ingest copies a file and returns a 280-char preview | An 800-page book cannot be compiled from a preview |
| No chapter split, TOC, or locator provenance | Agents cannot quote-check formulas |
| One generic page type | A strategy card is not a concept page |
| No math/table preservation | Implementation depends on equations |
| Codex skill only (`skills/llm-wiki`) | Cursor needs `.cursor/skills` (or a copy under a path Cursor loads) |
| Search is shell `rg` only | Fine at 50 pages; weak at 15 books × 20 chapters |
| Review is structural (frontmatter, Related) | Finance needs claim/contradiction lint |
| Compilation is fully manual agent labor | Correct for quality, but book-scale needs a chapter loop |

Verdict: **keep this harness, extend the vault schema and ingest pipeline, do not replace it with a vector DB.**

## 4. Best-shot architecture

Three layers, same as Karpathy, specialized for finance and coding agents.

```
┌─────────────────────────────────────────────────────────────┐
│  Agent surface (Cursor / Codex)                             │
│  AGENTS.md + skill: when/how to consult the vault           │
│  rg / qmd → read wiki pages → quote-check chapter sources   │
│  implement in the *strategy code repo* (separate)           │
│  write backtest lessons back into the vault                 │
└──────────────────────────┬──────────────────────────────────┘
                           │ LLM_WIKI_ROOT
┌──────────────────────────▼──────────────────────────────────┐
│  Layer B — compiled wiki (LLM-owned, git)                   │
│  strategies/  concepts/  methods/  claims/  contradictions/ │
│  sources/  playbooks/  results/                             │
│  index.md  log.md                                           │
└──────────────────────────┬──────────────────────────────────┘
                           │ cites
┌──────────────────────────▼──────────────────────────────────┐
│  Layer A — immutable chapter markdown                       │
│  _sources/books/<id>/ch-03-momentum.md                      │
│  _sources/papers/<id>.md                                    │
│  frontmatter: sha256, locators, edition, extractor          │
└──────────────────────────┬──────────────────────────────────┘
                           │ derived from
┌──────────────────────────▼──────────────────────────────────┐
│  Layer 0 — raw binaries (local, not in the code repo)       │
│  EPUB books (preferred), PDF/TeX papers. Do not index these.│
└─────────────────────────────────────────────────────────────┘
```

Keep the vault **out of the strategy codebase**. Cursor’s embedding index over a 400k-token book dump will pollute code search and waste tokens. The strategy repo should only contain a short rule/skill that points at `LLM_WIKI_ROOT`.

### 4.1 Layer A: ingest long books (EPUB first)

Prefer EPUB for books. An EPUB is already a zipped HTML book with a spine and a TOC (`nav` in EPUB3, NCX in EPUB2). That is the chapter split this architecture needs, without OCR or layout reconstruction.

**Format policy**

| Source | Format | Why |
|---|---|---|
| Trade / textbooks | **EPUB** | Native chapters, headings, tables as HTML, cheap deterministic convert |
| Academic papers | **PDF or TeX** | Rarely EPUB; arXiv TeX is even better than PDF when you have it |
| Scanned or fixed-layout “EPUB” | Treat as **PDF** | Image-page or FXL files have no real text layer |

Do not put MinerU/Docling on the happy path for books. Those tools exist to recover structure from PDF. EPUB already has the structure. Use the heavy PDF parsers only when the EPUB is missing, DRM-locked in a way you cannot legally use, or is a fake EPUB (page images).

Pipeline, not `ingest add book.epub` as a single blob:

1. **Store the original EPUB** (hashed) outside the Cursor-indexed tree, or under a vault path that agents do not embed wholesale.
2. **Unpack OPF + TOC.** Split on the publication TOC at chapter depth (usually nav/NCX level 1), not on token count. If one spine file holds the whole book, slice on TOC anchors inside that XHTML. Target 3k–12k words per chapter file.
3. **XHTML → markdown** with **pandoc** (`epub`/`html` → GFM, MathML → TeX). Extract images to `_sources/books/<id>/assets/` and keep relative links. Do not run an LLM to “rewrite” the chapter; conversion must be deterministic.
4. **Quality gate before compile:**
   - reject or fall back to PDF if a chapter is mostly `<img>` with almost no text
   - flag formulas that survived only as images (common in cheap publisher conversions)
   - keep HTML tables as markdown tables; if pandoc wrecks a table, store the original XHTML fragment next to the chapter
5. Store under `_sources/books/<book-id>/` with YAML:
   - `source_id`, `title`, `authors`, `year`, `edition`, `isbn`
   - `chapter`, `toc_path`, `spine_href`
   - locators: EPUB CFI or `chapter + heading` (print page numbers are a PDF luxury; do not pretend EPUB has them)
   - `sha256` of the EPUB, `extractor`, `extractor_version`
6. Write a **source card** in the wiki (`sources/adv-fin-ml.md`) with TOC and links to chapter files.
7. **Compile chapter-by-chapter.** One chapter per agent pass: extract claims, formulas, strategy fragments; merge into existing concept/strategy pages; log contradictions. Do not ask the model to read the whole book.

A 1000-page book becomes ~20–40 chapter files plus ~30–80 wiki pages over a few sessions, not one 800k-token blob.

**PDF fallback** (papers, or books with no usable EPUB): MinerU for equation-heavy PDFs; Docling for table-heavy PDFs; split on recovered headings. Same chapter-file contract so the wiki does not care how Layer A was produced.

Copyright: keep EPUB/PDF binaries and extracted chapter text in a **private local vault**. Do not commit copyrighted books to a public harness repo. Ingest only copies you are allowed to use; DRM removal is out of scope for this tool.

### 4.2 Layer B: page types that an implementer can code from

Keep the current contract (`id`, `title`, typed `tags`, `[[wikilinks]]`, `Summary` / `Related` / `Sources`). Specialize bodies.

**Strategy card** (`kind:strategy`) — the load-bearing type:

```yaml
id: "strategy/vol-targeted-momentum"
title: "Volatility-targeted cross-sectional momentum"
tags:
  - "kind:strategy"
  - "topic:momentum"
  - "asset:equities"
  - "horizon:medium"
  - "status:canonical"
aliases: ["vol-targeted MOM"]
source_paths:
  - "_sources/books/adv-fin-ml/ch-05.md"
```

Required sections:

- **Summary** — one paragraph, no recipe yet
- **Hypothesis** — what should be true in the data
- **Signal** — exact definition, lookbacks, skip periods
- **Universe / data** — what must exist; point-in-time rules
- **Portfolio construction** — weighting, vol target, rebalance, constraints
- **Costs and microstructure** — what the original result assumed
- **Parameters** — defaults and ranges, with source
- **Pitfalls** — look-ahead, survivorship, multiple testing, same-bar leakage
- **Acceptance tests** — what a backtest must assert before anyone trusts it
- **Open questions / contradictions** — links to `contradictions/*`
- **Related** / **Sources** — page-level citations (`[[sources/adv-fin-ml]]` + chapter + pages)

**Claim** (`kind:claim`) — one empirical or theoretical statement, with sample, period, metric, and a verbatim quote pointer into Layer A. Claims are how you stop the wiki from baking hallucinations in as fact.

**Method** (`kind:method`) — walk-forward, combinatorial purged CV, DSR, deflated Sharpe, transaction-cost models. These are shared by many strategy cards.

**Concept** — factors, regimes, metrics. Close to today’s generic page.

**Contradiction** — source A vs source B, and which one the desk currently follows.

**Result** — *our* backtests. This is the compounding loop: the KB is not only literature, it is literature plus what we actually ran.

**Playbook** — “how to take a strategy card to code in this repo.” Lives next to the skill.

Typed tags to keep search precise:

- `kind:` strategy | concept | method | claim | contradiction | source | result | playbook
- `topic:` momentum | mean-reversion | vol | carry | value | microstructure | costs | testing
- `asset:` equities | futures | options | fx | crypto
- `horizon:` intraday | daily | medium | long
- `status:` stub | canonical | disputed | deprecated

### 4.3 Retrieval: what the agent does at query time

Ordered, not optional menu:

1. Read `index.md` (hubs, tag registry, “how to traverse”).
2. `rg` over titles, ids, aliases, tags, headings.
3. `llm-wiki page resolve` / `links backlinks` when IDs matter.
4. Read 2–5 wiki pages, follow `[[wikilinks]]`.
5. If implementing or disputing a formula: open the cited chapter file and quote-check.
6. When `rg` + index start missing (roughly >200 canonical pages or >10 books): run `qmd query` over the vault (hybrid BM25 + vectors + rerank). Index wiki pages and chapter sources as **two collections** so a query can prefer compiled knowledge and fall back to raw chapters.

Do **not** stand up GraphRAG for v1. GraphRAG’s community reports are a compiled wiki you cannot grep, cannot diff, and cannot cheaply update. LightRAG is cheaper but still a parallel store that will drift from the markdown the agent actually edits. If multi-hop still fails after a well-linked wiki, revisit LightRAG as a *search index*, not as the source of truth.

Cursor file RAG: if the vault is a folder the agent can see (env var, extra workspace root, or MCP), Cursor’s own embeddings on **wiki pages** are a bonus. They are harmful on raw 1000-page extracts. Prefer chapter files < ~15k words.

### 4.4 Agent wiring

Two surfaces, one vault.

**In the vault / this harness**

- Keep `skills/llm-wiki` as the maintainer skill (ingest, review, lint).
- Add a Cursor-discoverable copy or symlink (`.cursor/skills/llm-wiki` or `~/.cursor/skills`), same `SKILL.md`.
- Add a second skill, `finance-strategy-kb`, that knows the page types above and the query loop (index → rg → pages → quote-check → implement).

**In the strategy code repo** (separate)

- `AGENTS.md`: before implementing or modifying a strategy, consult the vault; never invent look-ahead rules; cite the strategy card ID in the PR/commit.
- Do not vendor the books.

**Optional MCP**

- `qmd` MCP when hybrid search is needed.
- Skip a custom vector-DB MCP until the pilot says `rg` + `qmd` is insufficient.

## 5. Approaches surveyed and when to use them

| Approach | Best at | Worst at | For this project |
|---|---|---|---|
| **Compiled LLM wiki** | Synthesis, contradictions, compounding, agent navigation | Whole-book ingest, entity lookup at huge scale | **Primary store** |
| **File RAG / agentic grep** | Exact terms, current files, coding agents | Unstructured 1000-page blobs | **Primary query path** |
| **qmd / hybrid BM25+vector** | Scaling a markdown vault past the index file | Being a knowledge model | **Add at ~10 books** |
| **Contextual retrieval** | Finding the right *passage* in long sources | Recipes, pitfalls, cross-book links | **Quote-check layer** |
| **RAPTOR** | “What is this long doc about?” multi-level summary | Incremental updates, inspectability | Optional book-overview pages; wiki already does this if you write part/chapter summaries |
| **GraphRAG** | Global theme questions over a static corpus | Cost, rebuilds, not agent-native | Skip for v1 |
| **LightRAG** | Cheaper graph retrieval, incremental | Parallel source of truth | Maybe later as index only |
| **Cursor @docs / codebase index** | Code + small docs in the repo | Mixing books into the code index | Skill + external vault, not @-the-EPUB |
| **NotebookLM-style chat RAG** | Human reading a book | Implementation, git, skills, tests | Not the agent interface |
| **Quant multi-agents** (RD-Agent(Q), AgentQuant) | Hypothesis → code → backtest loops | They still need a domain prior store | Complementary *downstream* of this KB, not a replacement |

RD-Agent(Q) is the closest research cousin on the *execution* side (hypothesis → implement → backtest → schedule next experiment, with a graph-shaped knowledge store of *runs*). It does not solve literature compilation. The wiki should feed that loop; backtest `results/` pages should feed back.

## 6. Hallucination and “baked-in facts”

The real objection to wikis is that a bad summary becomes canon. For trading code that is unacceptable.

Mitigations that belong in the skill, not in a vector DB:

- Every numeric claim and formula on a strategy card must cite a Layer A chapter + locator (heading, EPUB CFI, or print page range when the source is PDF).
- Claims are first-class pages; strategy cards link to claims rather than restating numbers.
- Ingest is chapter-sized and reviewed (you already prefer human-in-the-loop ingest in the Karpathy pattern).
- Lint: unresolved links, claims without `source_paths`, strategy cards missing **Pitfalls** / **Acceptance tests**, duplicate titles.
- Quote-check step is mandatory before code generation, not optional.
- Git history on the vault is the rollback for a bad compile.

## 7. Pilot: cheapest way to learn if this is right

Do not ingest a library. Run one vertical slice.

1. Pick **one textbook EPUB** (equation-heavy if possible) and **five papers** (PDF/TeX) you actually implement from.
2. Convert and split on the EPUB TOC; confirm tables and MathML survive on two nasty chapters. If formulas are images, that book is a PDF-fallback candidate, not a reason to abandon EPUB-first.
3. Compile ~40 wiki pages including **three strategy cards** with pitfalls and acceptance tests.
4. Wire the Cursor/Codex skill against a private vault.
5. Blind test: ask the agent to implement strategy #2 in a toy backtest harness **from the wiki only**, then from PDF-chat RAG, then from raw chapter `rg`. Score: correct signal definition, skip/look-ahead, costs, and tests.
6. Add `qmd` only if step 5 shows missed pages, not before.

Success looks like: the agent opens `strategy/...md`, quote-checks one chapter, writes code that matches the card, and files a `results/` note. Failure looks like: it still needs the whole book in context, or it invents parameters not on the card.

## 8. What to change in this harness (if we proceed)

Smallest useful increment, in order:

1. Vault schema docs: page kinds, tag taxonomy, strategy-card template.
2. EPUB → chapter ingest (TOC/spine split + pandoc to markdown; PDF/TeX fallback for papers and broken EPUBs).
3. Cursor skill + `finance-strategy-kb` query/ingest loops (chapter-by-chapter compile).
4. Claim lint in `review` (missing sources, missing Pitfalls on `kind:strategy`).
5. Optional `qmd` collection hooks in the skill references.

Until those exist, this repo is a **good wiki runtime** and a **poor book ingestor**. That is expected: it was built as a pluggable Codex harness, not a finance library.

## 9. Bottom line

- **Best shot:** compiled, git-backed markdown wiki with finance-specific strategy cards, chapter-level source files, agentic search, and later `qmd`.
- **This repo:** right pattern, right split (skill vs CLI vs vault). Extend it; do not replace it with RAG-as-the-KB.
- **RAG’s role:** retrieval over chapter markdown for quote-check and scale, not the place where strategy knowledge lives.
- **GraphRAG/RAPTOR:** compiled knowledge by another name, worse for Cursor. Revisit only if the wiki’s explicit links fail at synthesis.
- **Long books:** prefer EPUB, split on the publication TOC, compile per chapter, never dump 1000 pages into Cursor’s project index. PDF is the paper path and the fallback when the EPUB is image-only.
