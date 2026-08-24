# Local RFP Research & Production System — Research and Build Plan

For an architecture firm competing on public and institutional work, with all client-confidential processing kept in-house.
**Research date: August 2026.**

---

## 0. Two findings that change the brief

Before the stack, two things worth resolving, because both change what you build.

### Finding 1 — "PDF back into InDesign" is the wrong direction

You asked for: deck → PDF → InDesign. That round-trip is lossy and it's the reason PDF-to-InDesign converters ([PDF2ID](https://www.recosoft.com/products/pdf2id/), [PDFMarkz](https://markzware.com/pdfmarkz/pdfmarkz-vs-pdf2id-comparison-pdf-to-adobe-indesign-file-converters/)) exist as commercial products with mixed results — they reverse-engineer structure that was already thrown away when the PDF was written. A PDF has no concept of a paragraph style, a linked image, or a master page. Anything the converter gives you back is a heuristic guess, and it's guessing on every single deck you produce, forever.

**Do this instead.** InDesign's native interchange format, **IDML**, is an open ZIP-of-XML package — stories, spreads, master spreads, styles, resources — that can be written programmatically without InDesign in the loop. So:

```
structured RFP data (JSON)
        │
        ├──────► IDML ──────► InDesign (fully editable, styled, on-brand)
        │          │
        │          └────────► PDF  (via InDesign export, or headless)
        │
        └──────► PDF (fast review copy, via Typst — no Adobe needed)
```

**IDML becomes the source of truth, and PDF becomes an output of it — never an input.** Your designers open a real InDesign file with live paragraph styles and linked images, not a traced approximation.

The ecosystem is real and catalogued at [paged-media/awesome-idml](https://github.com/paged-media/awesome-idml):

| Language | Library | Note |
|---|---|---|
| Python | [SimpleIDML](https://github.com/Starou/SimpleIDML) | Compose/split/merge IDML packages. In production at Le Figaro for classified-ad magazines. **Start here.** |
| JS/TS | `idmlkit` | Parse and safely edit with layout preservation; markets itself as AI-native |
| JS/TS | `DeepIDML` | Parser extracting styles to JSON/CSS |
| Rust | `idml-to-pdf` | Renders IDML to PDF comparable to InDesign's own export — a headless PDF path |
| PHP | `idml-json-converter` | IDML ↔ JSON with CLI |
| Java | Apache Tika `IDMLParser` | Text/metadata extraction |

**The honest caveat:** Adobe last formally published the IDML specification for **CS6 in 2012** and then withdrew it from their developer site. The format is stable and forward-compatible, but you are building against the community-maintained IDML Cookbook and idml.dev rather than a vendor-supported spec. Budget for that. It is still a far better bet than PDF reverse-engineering, because the failure mode is "a style didn't map," not "the layout came back as 400 loose text frames."

**And the design constraint that follows:** this system **fills templates, it does not design.** Your designers build the InDesign master templates, export them to IDML once, and the tool injects content into tagged frames. That is exactly what you want for brand consistency across a competitive pursuit — and it is also the only version of this that actually works.

### Finding 2 — for A&E work, "value in the RFP" is not about price

Architecture and engineering procurement runs under the **Brooks Act**, which mandates **qualifications-based selection (QBS)**. Agencies issue RFQs, firms respond with **SF330 packages**, and selection happens on qualifications, past performance, and team — with price negotiated only *after* the most-qualified firm is chosen.

So the thing your tool should be extracting is **not** pricing intelligence. It is:

1. **Hard gates / disqualifiers** — state licensure, insurance and bonding limits, local-office requirements, DBE/MBE/WBE participation minimums, minimum prior-project thresholds. These decide go/no-go in ten minutes instead of ten hours.
2. **The evaluation rubric and its weights.** This is the single most valuable object in any RFP and most firms skim it. If "Past Performance on Similar Facilities" is 40 points and "Design Approach" is 15, that tells you exactly what to write and what to cut.
3. **Fit score against your own past-project database** — the part only a local system can do, because that database is your confidential crown jewels.
4. **Incumbent signal.** SAM.gov publishes *award* notices, not just solicitations. Pull the agency's award history and you can often tell whether you're walking into an open competition or a locked-in incumbent renewal. Knowing which pursuits to *skip* is worth more than any deck.

Your competitors are "savvy" — assume they respond fast and look good. The edge available to you is not response speed, it's **pursuit selection**: bidding on fewer, better-matched RFPs with sharper qualification mapping. Build the go/no-go scorer first.

---

## 1. Reference architecture

Five layers. Each independently swappable.

```
┌─ L1 INGEST ──────────────────────────────────────────────┐
│  SAM.gov API · state/city portals · email · manual drop  │
└──────────────────────────┬───────────────────────────────┘
┌─ L2 PARSE ───────────────▼───────────────────────────────┐
│  Docling / Marker → structured doc + tables + layout     │
└──────────────────────────┬───────────────────────────────┘
┌─ L3 ANALYZE (fully local) ───────────────────────────────┐
│  local LLM + RAG over YOUR past projects & staff CVs     │
│  → gates · rubric · fit score · win themes · go/no-go    │
└──────────────────────────┬───────────────────────────────┘
┌─ L4 COMPOSE ─────────────▼───────────────────────────────┐
│  JSON content model  →  IDML  →  InDesign  →  PDF        │
│                      └─────────────────────► Typst → PDF │
└──────────────────────────┬───────────────────────────────┘
┌─ L5 REVIEW ──────────────▼───────────────────────────────┐
│  human sign-off gate — always, before anything ships     │
└──────────────────────────────────────────────────────────┘
```

---

## 2. Tool selection, layer by layer

### L1 — Ingest

| Source | How | Notes |
|---|---|---|
| **[SAM.gov Get Opportunities API](https://open.gsa.gov/api/get-opportunities-public-api/)** | Free API key, JSON, filter by NAICS **541310** (Architectural Services), **541320** (Landscape Architecture), **541330** (Engineering) | ~1,000 requests/day. Poll nightly. Also pull *award* notices for incumbent detection. |
| State / city / university / K-12 portals | Each is bespoke. Start with your 5 highest-value agencies, hand-write a fetcher each | This is unglamorous and it's where the real regional work lives |
| Aggregators (FindRFP, BidNet, Dodge) | Paid subscriptions | Buy only after the internal pipeline proves out |
| Email + manual | Watched folder | Many institutional RFPs arrive by relationship, not portal |

### L2 — Parse

Open-source PDF parsing got genuinely good in 2026. RFPs are the hard case: scanned addenda, multi-column, tables of evaluation criteria, forms.

| Tool | Pick it when | Trade-off |
|---|---|---|
| **[Docling](https://github.com/DS4SD/docling)** (IBM) | **Default choice.** MIT license, runs pure CPU, ingests PDF/DOCX/PPTX/email, OCR is optional and skipped entirely on born-digital PDFs | Slower at large batch scale |
| **Marker** (Datalab) | You need throughput and have a GPU; strongest table extraction in 2026 benchmarks | More restrictive licensing — **read it before committing** |
| **MinerU** | Very complex layouts, or non-English documents | Heavier stack |

Start with Docling. The MIT license and CPU-only operation matter more than raw speed at your volume, and "never OCRs a text-layer PDF" is exactly right for government RFPs.

### L3 — Analyze (the layer that must be local)

**Inference runtime**

| Runtime | Use when |
|---|---|
| **Ollama** | Single-user or small-team. Easiest path. Start here. |
| **vLLM** or **SGLang** | Multiple concurrent users. Ollama has no continuous batching. |
| **MLX** | Apple Silicon, best throughput on Mac |

**Models** — RFPs are long, so context length is the binding constraint:

- **Qwen3-30B-A3B-Instruct** — MoE, ~256K context. Best performance-per-VRAM for this job. **Recommended starting point.**
- **Qwen3-235B-A22B** or **DeepSeek-R1** — if you buy serious hardware and want maximum reasoning quality
- **Phi-4-mini** — 3.8B with 128K context, runs without a GPU. Useful as a fast triage pass before the expensive model.

A good pattern: **cheap model triages, expensive model analyzes.** Phi-4-mini reads every new solicitation and kills the obvious no-fits; Qwen3-30B does deep work on the survivors.

**Retrieval over your own corpus** — past proposals, SF330s, project sheets, staff CVs, photography:

- **Embeddings:** Qwen3-Embedding-4B or -8B (pullable from Ollama), or BGE / Nomic
- **Vector store:** **pgvector on Postgres** if you want one database for everything (recommended — you already need relational data for pursuits, staff, projects). **Qdrant** if you want a dedicated engine. **LanceDB** if you want zero server.

Retrieval quality here *is* the product. Your firm's differentiator is "we did three of these exact facilities" — the system has to surface that automatically.

### L4 — Compose

**Two outputs from one JSON content model:**

- **Fast PDF (no Adobe):** **Typst** — modern, fast, far easier than LaTeX, PDF-native. Use `Touying` for slide decks. Good for internal review copies and go/no-go briefs. Quarto bundles the Typst CLI if you'd rather author in Markdown.
- **Real deliverable:** **SimpleIDML** injects content into your designers' IDML templates → opens in InDesign fully editable → designers finish → export final PDF.

Do not try to have the LLM produce layout. It produces **structured content**; the template produces layout.

### L5 — Review

A hard human gate. Non-negotiable — see §5.

---

## 3. Hardware

One constraint drives everything: **InDesign runs only on macOS and Windows.** There is no Linux InDesign. So if InDesign is in your loop — and it is — your design workstation is Mac or Windows regardless of where inference runs.

**Path A — Single Mac (simplest)**
Mac Studio, M-series Ultra, **128GB+ unified memory**. Runs the models via Ollama/MLX *and* the full Adobe stack on one machine. No networking, no second box, no Linux admin. For a firm of 10–50 people this is very likely the right answer.

**Path B — Split (more headroom)**
Linux + NVIDIA inference server (48GB-class workstation GPU, e.g. RTX 6000 Ada) serving vLLM over the LAN, plus existing Mac/Windows design workstations calling it. Better concurrency and better price-per-token, at the cost of running two environments.

Industry reporting puts credible private-AI deployments for mid-sized firms at roughly **$10–15K of hardware** in 2026. That is the right order of magnitude for either path.

**Start on Path A.** Move to B only when concurrency actually hurts.

---

## 4. Privacy — what "local" honestly buys you

You framed this as addressing client privacy concerns, so it deserves precision rather than reassurance.

**What running locally genuinely protects:**
- Your **past-project database, staff CVs, fee history, and prior proposals** — the actual confidential asset. These never leave your network. This is the real win and it's a big one.
- **Client-confidential program documents** shared under NDA during a pursuit.
- No third-party retention, no training on your data, no vendor breach surface.

**What it does not protect, and you should say so out loud:**
- **Querying SAM.gov reveals interest.** Every API call tells GSA's infrastructure which NAICS codes and agencies you're watching. It's low-sensitivity, but it is not zero, and it is not local.
- **Genuine "deep research" on the open web cannot be local.** Fetching a page means contacting that server. You can proxy and batch it, but you cannot web-research privately by running a model on your own metal.
- **Model weights are not a confidentiality control.** A local model with a badly scoped retrieval index will happily put Client A's confidential program into Client B's proposal. Access control at the retrieval layer matters more than where the GPU sits.

**The design principle that follows: split the two planes.**

| Plane | Sensitivity | Where it runs |
|---|---|---|
| **Public opportunity data** (solicitations, awards, agency history) | Low | External calls are fine |
| **Internal corpus** (projects, CVs, fees, client documents) | High | Never leaves the building |

Cross them in one direction only: public RFP text comes *in* to be scored against your internal corpus. Nothing from the internal corpus goes *out*. Enforce that in code, not in policy.

Also worth doing properly: **per-client access scoping in the vector store**, an **audit log of every retrieval**, and a written data-handling note you can hand to a client who asks. That document is itself a competitive advantage in institutional pursuits — most of your competitors are pasting RFPs into a consumer chatbot and cannot say otherwise.

---

## 5. What NOT to build

Hard-won failure modes for this exact category of tool:

- **Do not auto-submit anything.** Ever. A human signs off on every outbound document.
- **Do not let the model write past-performance claims.** Project values, dates, square footages, and client references must come from your structured database by lookup, never from generation. A hallucinated project reference in an SF330 is a disqualification and potentially a false claim to a government agency.
- **Do not build layout generation.** Templates, filled.
- **Do not build a CRM.** You have one. Integrate.
- **Do not start with the deck generator.** It's the fun part and the least valuable. Go/no-go scoring first.
- **Do not skip the eval set.** Hand-label 20 past RFPs with the correct gates, rubric weights, and your actual go/no-go decision. That's your regression test. Without it you cannot tell whether a model swap helped or hurt.

---

## 6. Build sequence

**Phase 0 — Prove the value, ~2 weeks, no infrastructure**
Manually score your last 20 pursuits. What did you win, what did you lose, what did you waste effort on? Extract the gates and rubric weights by hand. **This becomes your eval set and it will tell you whether the tool is worth building at all.** If your win rate problem is relationships rather than response quality, software will not fix it.

**Phase 1 — Ingest + triage, ~3 weeks**
SAM.gov API → Postgres. Docling parsing. Phi-4-mini triage against hard gates. Output: a daily digest email of live opportunities that pass your gates. **This alone is worth the project.**

**Phase 2 — Deep analysis, ~4 weeks**
Qwen3-30B + pgvector over your past projects and CVs. Output per opportunity: rubric extraction with weights, fit score with named supporting past projects, incumbent read from award history, go/no-go recommendation with reasoning. Human decides.

**Phase 3 — Compose, ~4 weeks**
JSON content model → Typst → internal go/no-go brief PDF. Get this loop tight before touching Adobe.

**Phase 4 — IDML, ~4–6 weeks**
Designers build 2–3 InDesign templates (SF330 package, qualifications deck, cover letter). Export IDML. SimpleIDML injection. Round-trip test: does it open clean in InDesign with live styles? Budget real time here — this is the phase with the most unknowns, because of the withdrawn spec.

**Phase 5 — Harden**
Access scoping, audit logging, the eval suite in CI, the client-facing data-handling document.

Roughly **4–5 months** to Phase 4 with one competent developer part-time. Phases 1 and 2 deliver most of the value and land inside two months.

---

## 7. Honest risks

| Risk | Severity | Mitigation |
|---|---|---|
| IDML spec is community-maintained, withdrawn by Adobe since CS6 | Medium | Prototype the round-trip in Phase 0 before committing to Phase 4. Fall back to Typst-only PDF if it fights you. |
| Local model quality below frontier cloud models | Medium | True. Mitigate with retrieval quality and human review, and re-evaluate quarterly — open weights are moving fast. |
| State/city portals have no APIs | High | Real cost. Hand-written fetchers, 5 agencies at a time. Accept the grind. |
| Hallucinated project facts | **Critical** | Structured lookup only for all factual claims. Never generation. |
| Marker licensing | Low | Read it, or just use Docling. |
| Building a tool nobody uses | High | Phase 0 exists to kill the project early if the value isn't there. |

---

## 8. What I need from you

These change the recommendation materially:

1. **Firm size and who builds this?** In-house developer, an outside contractor, or you assembling it yourself? Everything above assumes at least one person comfortable with Python.
2. **Mac or Windows shop?** Decides Path A vs B, and whether MLX is on the table.
3. **How many RFPs do you see per month, and how many do you actually pursue?** If it's 5 and 2, this is a weekend of scripting, not a platform.
4. **Public/government work, private/institutional, or both?** SF330 and Brooks Act only govern the public side. Private-client pursuits are a different document entirely.
5. **Does "local" mean self-hosted-on-your-LAN, or genuinely air-gapped?** Air-gapped kills the SAM.gov ingest and changes the whole L1 design.
6. **Do you already have your past projects in structured form** — a database or spreadsheet with values, dates, clients, square footages, photos — or is it scattered across old InDesign files? **If it's scattered, that's Phase 0.5 and it's the real work.**

Number 6 is usually the honest bottleneck. The analysis layer is only as good as the project database behind it, and most architecture firms do not have one.

---

## Sources

[SAM.gov Get Opportunities Public API](https://open.gsa.gov/api/get-opportunities-public-api/) · [SAM.gov Contract Opportunities](https://sam.gov/opportunities) · [SF330 / Brooks Act QBS for A&E](https://samsearch.co/industries/architecture-engineering) · [awesome-idml](https://github.com/paged-media/awesome-idml) · [SimpleIDML](https://github.com/Starou/SimpleIDML) · [PDF2IDML](https://github.com/yzyly1992/PDF2IDML) · [PDF2ID](https://www.recosoft.com/products/pdf2id/) · [PDFMarkz](https://markzware.com/pdfmarkz/pdfmarkz-vs-pdf2id-comparison-pdf-to-adobe-indesign-file-converters/) · [Docling vs Marker vs MinerU benchmark](https://adityamangal98.medium.com/docling-vs-marker-vs-mineru-the-ultimate-open-source-pdf-parser-benchmark-2026-which-is-best-a36ecbb6c6b1) · [PDF parsing for RAG 2026](https://builderai.tools/blog/pdf-parsing-for-rag-mineru-docling-marker-compared) · [Best local embedding models 2026](https://www.promptquorum.com/power-local-llm/best-embedding-models-local-rag-2026) · [Vector DB comparison 2026](https://4xxi.com/articles/vector-database-comparison/) · [Open-weight LLMs to run locally 2026](https://huggingface.co/blog/daya-shankar/open-source-llm-models-to-run-locally) · [Private LLM deployment guide](https://petronellatech.com/blog/private-ai-deployment-guide-enterprise/) · [Quarto + Typst PDF](https://quarto.org/docs/output-formats/typst.html) · [InDesign scripting & automation](https://helpx.adobe.com/indesign/desktop/automation-and-scripting/document-automation/automate-workflows-with-scripts.html)
