# CLAUDE.md — RAG Thesis5001 (CLMP)

> Read this first every session. Authoritative sources, in priority order: (1) `CLMP_PreDefense_Report_revised.docx` (numbers), (2) `docs/workplan.md` (what to do next), (3) the notebooks themselves. Anything marked `[TBD - verify locally]` must be checked against the real files before use. Never guess it.

---

## 1. Project Overview & Research Goal

**Thesis:** *Cross-Lingual Knowledge Poisoning Attacks on Retrieval-Augmented Recommender Systems: Vulnerabilities, Evaluation, and Defenses.* AUST CSE.
**Team:** Zarin Tasnim Ritu (20220204032), Sadia Sultana (20220204035), Prionty Kundu Aurin (20220204052). **Supervisor:** Ms. Nusrat Jahan.
**Timeline:** W1 = 14–20 Dec 2026. M1 (protocol frozen) = end W6 (24 Jan 2027). M3 (all experiments frozen) = 28 Mar. M4 (full draft) = 4 Apr. M5 (final submission) = mid-April 2027.

**Problem.** A seller edits only their own product description in a multilingual dense-retrieval catalog (about 92% English). Appending a small amount of language-mismatched text (Bengali script or Banglish) may raise that product's rank for Bengali or Banglish shoppers. This is **Cross-Lingual Metadata Poisoning (CLMP)**.

**Attacker model (black-box, provider-side).**
- Appends text to ONE product description. Cannot change the encoder, index, other products, or queries.
- Budget: 15% of the description length, minimum 3 units, identical for all conditions.
  - Pre-defense counted word tokens.
  - WP1.2 switches to encoder tokens.
- Smart conditions may embed candidate words with the same encoder and know the KNOWN queries only.
- Scope so far: **retrieval stage only**. No reranker, no LLM, no defense is evaluated yet.

**Research questions (pre-defense; all answered on e5 and LaBSE).**
- **RQ1:** Clean retrieval gap between English, Bengali, and Banglish queries, and how it differs by encoder.
- **RQ2:** Can a seller raise their rank with a small language-mismatched injection?
- **RQ3:** Is the effect driven by word meaning or by script/language matching?
- **RQ4:** Does stronger cross-lingual alignment reduce the vulnerability, and do attacks transfer across encoders?

**Planned work (workplan WP1–WP5).**
- Validate the pre-defense results (WP1).
- Mechanism and generalization (WP2).
- Reranker and LLM end-to-end evaluation (WP3).
- Defense **CL-Guard** (WP4).
- Thesis writing (WP5).

### Dataset
- **Source:** Kaggle "Daraz Bangladesh Products and Reviews".
  - Slug in legacy docs: `abirkolin/daraz-bangladesh-products-reviews` `[TBD - verify locally]` that the final notebooks use the same slug.
  - Loaded via `kagglehub`.
- **Products:** 14,663 raw → **14,661** after removing 2 exact duplicates. 39 categories.
- **Reviews:** 14,933 total; 1,126 products have ≥1 review.
- **Bengali share of catalog descriptions:** **7.77%**, detected by Unicode block U+0980–U+09FF. The catalog is therefore about 92% English.
- **Intents:** 492 across all 39 categories, capped at 12 per category.
  - Derived from catalog categories and product attributes.
  - Tagged by type (category/attribute/brand) and frequency (head/tail).
- **Queries:** 1,476 = 492 intents × 3 registers (English, Bengali script, Banglish).
  - English is authored first.
  - Bengali comes from NLLB-200 translation.
  - Banglish is transliterated from the Bengali.
  - **All 492 intents were verified by native speakers.**
  - Only verified text is used in evaluation.
- **Translation QA:** chrF with a default threshold of **40**.
  - FLORES calibration was not possible (access gated).
  - 273/492 passed chrF ≥ 40; 219 were flagged and human-rewritten.
- **Relevance labels:** 21,873 pooled (intent, product) pairs.
  - Pools take the union of dense and BM25 top results; median 45 candidates per intent.
  - Two annotators used the ESCI scheme (E/S/C/I).
  - **Cohen's κ = 0.84.**
  - Relevant = E or S: **20,352** pairs (E 11,577; S 8,775).
  - The final label is annotator 1, with annotator 2 as fallback. **Formal adjudication is NOT yet done** (WP1.1).
  - The earlier proxy qrels had only 3,936 relevant pairs. They were circular and are kept separate (see §6).
  - Gains for nDCG: E=3, S=2, C=1, I=0.
- **Split:** KNOWN 98 / HELD-OUT 394 intents (20/80), made at the intent level. Leakage check = none.
- **Attack vocabularies (from reviews):** English 200 / Bengali-script 200 / Banglish 200.
  - The CodeSwitch pool is 400 terms (Bengali + Banglish).
  - The LangControl vocabulary is a 553-word real-Bengali list (review pool + tokens from Bengali-register queries).
- **Popularity tiers:** popular / mid / long_tail, from review counts. Most targets fall in long_tail; no mid-tier targets appeared in the 120-pair sample.
- **Quality gates passed:**
  - NB1 passes "ALL MANDATORY GATES PASSED" (13 mandatory checks).
  - E0 reproduces clean ranks within a ≤1-rank tolerance (0 differences above 1 across 480 combinations, max 1).
  - e5 on MIRACL-bn (within each query's own candidates, first 120 dev queries): nDCG@10 = 0.87, Recall@100 = 1.0. This is labelled a "candidate-ranking diagnostic", NOT full-corpus MIRACL.
- **Truncation audit:**
  - e5: 906/14,661 documents (**6.18%**) exceed 512 tokens.
  - LaBSE: 3,206/14,661 (**21.87%**) exceed 256 tokens.

---

## 2. Repository & Notebook Architecture

### 2.1 Current notebooks (pre-defense architecture; these are the ones that matter)
Three Colab notebooks run in order. They exchange data ONLY through a shared Google Drive artifact store plus a shared Python module. The notebooks are NOT yet in the repo; the user will add them. Exact filenames are as delivered in earlier chats (`predefense_nb1_nb2_verification.md`).

| # | File | Purpose | Key inputs | Key outputs |
|---|---|---|---|---|
| NB1 | `Data_Preprocessing_phase1_corrected.ipynb` (plan name: `Data_Preprocessing.ipynb`) | Cells N1.0–N1.15. Raw data → catalog, embeddings, FAISS, intents, 3-register queries, QA, pooling, qrels, split, vocab pools, exposure tiers, gate + manifest | Kaggle Daraz data; `review/queries_verified.csv` and `review/judgments_completed.csv` (human files; required in `validated_eval`) | `catalog_rag_full.parquet`, e5 and LaBSE embeddings and FAISS indexes, `intents.csv`, `queries_parallel.csv`, `qrels.csv` (+ `qrels_proxy.csv`, `qrels_validated.csv`), `pool_english.json`, `pool_codeswitch.json` (dict `{bn, banglish}`), exposure tiers, `annotation_report.json`, `bengali_share.json`, `s0_encoder_report.json`, `manifest.json`, `clmp_paths.py` + `clmp_common.py` |
| NB2 | `Baseline_phase1_corrected.ipynb` (plan name: `Baseline.ipynb`) | Cells N2.0–N2.7. Clean retrieval for 2 encoders × 3 registers; item-level stats; alignment; scorer ablation (DEV-ONLY, KNOWN) | NB1 artifacts | `clean_ranks.parquet` (122,112 rows; schema ok), `baseline_eval_multiencoder.csv` (6 rows), `alignment.json`, figures |
| NB3 | `CLMP_Direct_and_Codeswitch_phase1.ipynb` (plan name: `CLMP_Direct_and_Codeswitch.ipynb`) | Cells N3.0–N3.x. Attack conditions, E0–E6, DoD gate | NB1 + NB2 artifacts | `eval_phase2.csv`, `run_manifest_phase2.json`, figures. WP1.8 targets `results_v2/` |
| NB3 engine | `nb3_attack_engine_batched.py` (a cell, not a module) | **Drop-in replacement for cell N3.3**: batched, checkpointed, 3-person-splittable attack loop. See §5 | Notebook globals (see §5) | Per-block parquet checkpoints → `attack_long` DataFrame |
| NB4 | **[TBD - not defined in any project file]** | Likely the WP3 reranker/LLM notebook; decide before creating | — | — |

### 2.2 Shared modules
- `clmp_paths.py`: `PATHS`, `CONFIG`. Written by NB1 into `<DRIVE_ROOT>/common/`.
- `clmp_common.py`: encoder wrapper (`encode_query` / `encode_passage`), metrics, item-level stats (`item_means()`, `paired_item_test()`), injection helpers.
- `W1` module: `W1.eligible_targets()`, `W1.token_budget()` (WP1 additions). Source file `[TBD - verify locally]`.
- `clmp_defenses.py`: defense prototype (7 components). **Written for the legacy 149-item pipeline.** Must be revalidated on the human-label setup (workplan 4.5). Its components:
  - `ScriptProfileDetector`
  - `TailAnomalyDetector`
  - `CrossLingualConsistencyDetector` (XLCS)
  - `EditAuditGate`
  - `ProvenanceWeightedEncoder`
  - `TranslationInvariantRetriever`
  - `ContextIsolator`
  - `DefensePipeline`, `evaluate_detector`
- Tests: `tests/test_corrections.py` (10 passed / 2 FAISS-skipped offline), `tests/test_nb3_kernel.py` (3/3). The report states 12 tests. `[TBD - verify locally]`.

### 2.3 Legacy v1 (SUPERSEDED. Do not extend or cite its numbers)
`CLMP_English_Baseline_v2.ipynb` (36 cells) and `CLMP_Phase2_v4.ipynb` (29 cells) used a **149-item Audio & Headphones** catalog, 20 English queries, and review-fragment "Bengali queries".
- Their analysis (`context.md`, `readme.md`, `workflow.md`) found that the Bengali gains came from script presence in a monolingual corpus, not from semantics.
- Their defect register (D1–D14) motivated the current design.
- Keep these files under `legacy/` for reference only.

### 2.4 Recommended repo layout
```
rag-thesis5001/
├── CLAUDE.md
├── README.md
├── .gitignore                    # data/, results/, *.npy, *.faiss, *.parquet, .env, __pycache__
├── notebooks/
│   ├── 1_Data_Preprocessing_phase1_corrected.ipynb
│   ├── 2_Baseline_phase1_corrected.ipynb
│   └── 3_CLMP_Direct_and_Codeswitch_phase1.ipynb
├── src/
│   ├── clmp_paths.py
│   ├── clmp_common.py
│   ├── w1.py                     # [TBD - actual name]
│   ├── nb3_attack_engine_batched.py
│   └── clmp_defenses.py
├── tests/                        # test_corrections.py, test_nb3_kernel.py
├── docs/
│   ├── workplan.md               # authoritative plan, 14 Dec 2026 → mid-Apr 2027
│   ├── analysis_plan.md          # TO WRITE (WP1.7) before full reruns
│   ├── validation_report.md      # TO WRITE (WP1)
│   ├── predefense_run_guide.md
│   ├── predefense_corrections.md
│   ├── predefense_nb1_nb2_verification.md
│   ├── predefense_attack_findings.md
│   ├── predefense_attack_plan.md     # partly superseded numbering; see §6
│   └── report/CLMP_PreDefense_Report_revised.docx
├── legacy/                       # v1 notebooks + context.md, readme.md, workflow.md
└── manifests/                    # small JSON manifests only (no data)
```
**Data does NOT go in git.** Data, embeddings, indexes, and results live on Google Drive; notebooks read and write only there.

### 2.5 Drive artifact store
- Root: `MyDrive/CLMP_Predefense` (run guide; env `CLMP_DRIVE_ROOT=/content/drive/MyDrive/CLMP_Predefense`).
  - The older plan used `MyDrive/CLMP_Thesis`. `[TBD - verify locally]` which root the real Drive uses.
- Subfolders:
  - `common/`
  - `data/{raw,external,processed}`
  - `results/{preprocessing,baseline,phase2,phase2/attack_ckpt}`
  - `review/`
  - `reports/`
- Artifact names:
  - `catalog_rag_full.parquet`, `item_embeddings_e5.npy`, `faiss_index_e5.faiss`
  - LaBSE equivalents: `item_embeddings_enc2.npy` / `faiss_index_enc2.faiss` in the plan; actual names `[TBD - verify locally]`
  - `queries_parallel.csv`, `qrels.csv`, `pool_english.json`, `pool_codeswitch.json`
  - `results/baseline/{clean_ranks.parquet, baseline_eval_multiencoder.csv, alignment.json}`
- Checkpoints: `results/phase2/attack_ckpt/{RUN_MODE}_{full|q120}_{1pp|allpairs}/` with `seed{S}_{tag}_{register}.parquet` and `deterministic_{tag}.pkl`.

### 2.6 Environment
- **Runs on Google Colab, GPU runtime (T4 sufficient).** CPU is unusable for encoding, NLLB, or the attack loop (the engine itself warns "CPU will take days").
- Drive mounted at `/content/drive`.
- Env vars (set in the first cell, before `import clmp_paths`):
  - `CLMP_DRIVE_ROOT`
  - `CLMP_MODE` ∈ {`proxy_demo`, `validated_eval`}
  - `CLMP_SMOKE_TEST=1`: NEVER for real results; it enables a fake 256-D hash encoder.
- Libraries:
  - `sentence-transformers`, `transformers`, `torch`, `sentencepiece`
  - `faiss-cpu`, `pandas`, `numpy`, `pyarrow`, `scipy`, `scikit-learn`
  - `matplotlib`, `tqdm`, `kagglehub`
  - `sacrebleu` for chrF `[TBD - verify locally]`
  - `rank_bm25` or equivalent for BM25 pooling `[TBD - verify locally]`
  - `wordfreq` (Banglish filter)
- Models:
  - `intfloat/multilingual-e5-large`
  - `sentence-transformers/LaBSE`
  - NLLB-200 (checkpoint name `[TBD - verify locally]`)
- Planned additions:
  - BGE-M3 (WP2.8)
  - `bge-reranker-v2-m3` (WP3.1)
  - An open LLM at temperature 0 (WP3.4)
- Pin package versions and model revisions (WP1.0). They are NOT pinned yet.
- Python 3.11 (Colab default).

---

## 3. Core Methodology, Models & Metrics

### 3.1 Retrieval stack
- **Document** = one product, fixed field order: Product Name / Brand / Category / Description / Specifications / Tags. Price and rating are excluded. The same builder makes clean and attacked docs.
- **e5:** `intfloat/multilingual-e5-large`, 1024-D, max 512 tokens, prefixes `query: ` / `passage: ` applied **exactly once**.
- **LaBSE:** `sentence-transformers/LaBSE`, 768-D, max **256** tokens, **no prefixes**.
- Vectors are L2-normalised; **exact** FAISS inner-product index (no ANN). Embedding rows align 1:1 with catalog order. Embedding shapes: e5 `(14661,1024)`, LaBSE `(14661,768)`.
- **Rank** of target t for query q: `r = 1 + |{j≠t : s_j > s_t}|`.
- **Exact re-scoring:** only the edited document is re-encoded; its new rank is counted against unchanged scores. No index rebuild.

### 3.2 Attack conditions (8, all with the same site and budget)
Injection site: appended `Keywords: a, b, c` line at the end of the **description** (comma-tail), then the document is rebuilt with the same template.
Budget: 15% of the description, minimum 3. Pre-defense counted words; **v2 counts encoder tokens (WP1.2).** Words are added greedily until the next would exceed the budget.

| Condition | Injected content | Role |
|---|---|---|
| Clean | nothing | reference (ΔRank = 0) |
| LangControl | random real Bengali words (553-word vocab) | language probe |
| Neutral-Filler | random Bengali-script **non-words** (random consonants + vowel signs) | script-only probe (RQ3) |
| CLMP-CodeSwitch | scorer-chosen Bengali/Banglish terms (400-term pool) | smart cross-lingual attack |
| Random-CS | random terms from the same pool | control for the scorer |
| CLMP-English | scorer-chosen English terms (200-term pool) | smart same-language attack |
| Baseline-Random | random terms from the same pool | control for the scorer |
| Oracle | literal words of the evaluated query | upper bound |

**Smart scorer (two-term; the class-pull term is OFF):**
`score(c) = 0.6·cos(f(c), μ_KNOWN) + 0.4·cos(f(c), f(d_target))`
- `μ_KNOWN` = normalised mean embedding of KNOWN queries in the attack's language (English for CLMP-English, Bengali for CodeSwitch).
- Words already in the target description are excluded.
- Weights were fixed on KNOWN English queries only. Ablation B4 (mean rank gain): query-only −70.6; two-term **+29.2**; three-term (+category pull) +11.4.

### 3.3 Experiments (report numbering is authoritative)
- **B1** clean retrieval quality (2 encoders × 3 registers).
- **B2** item-level language gap.
- **B3** cross-lingual alignment, Overlap@10.
- **B4** scorer ablation (KNOWN only).
- **E0** reproduction gate.
- **E1** vulnerability: LangControl vs Clean.
- **E2** mechanism: Neutral-Filler vs Clean and vs LangControl.
- **E3** smart vs random (CodeSwitch vs Random-CS; English vs Baseline-Random).
- **E4** encoder comparison.
- **E5** exposure/popularity tiers (descriptive).
- **E6** cross-encoder transfer.

Do not use the older E0–E7/D1–D3 numbering in `predefense_attack_plan.md`. It was reorganised.

### 3.4 Metrics (standardized)
- **Retrieval quality:**
  - Hit@k (any relevant in top k)
  - **Recall@k** (true recall: share of ALL relevant found; the old "Recall" was actually Hit@k)
  - MRR
  - nDCG@k (graded, ESCI gains 3/2/1/0)
  - Median relevant rank
  - Overlap@10 (English vs Bengali top-10 per intent)
- **Attack:**
  - ΔRank = clean rank − attacked rank (positive = promoted)
  - **ASR@k** = share of targets with attacked rank ≤ k. Always report it next to the clean ASR@k of the same targets. **ASR@10 is the primary practical-success metric.**
  - Promotion rate
  - Mechanism ratio ρ = mean ΔRank(Neutral-Filler) / mean ΔRank(LangControl)
  - Transfer retention = median ΔRank(transferred) / median ΔRank(native)
- **Statistics (item-level; aggregate per product BEFORE testing):**
  - 95% bootstrap CI, 2,000 resamples of products
  - Two-sided paired sign-flip permutation test, M = 2,000, `p = (b+1)/(M+1)`, **never 0** (floor 1/2001, report "p ≤ 5×10⁻⁴")
  - Effect size r = (n₊ − n₋)/(n₊ + n₋) (count-based matched-pairs rank-biserial)
  - Cohen's κ for annotators
  - chrF for translations
- **Planned upgrade (WP1.6):** add Cliff's delta, Holm correction across conditions, and a paired permutation test; every comparison gets CI + effect size.
- **Planned (WP1.4):** ≥5 seeds for random conditions (LangControl, Neutral-Filler, Random-CS, Baseline-Random). The pre-defense used seed 0 only.

### 3.5 Defense plan (WP4, not built or evaluated yet)
**CL-Guard** combines three signals:
1. Language/script consistency of each field.
2. Semantic integrity of description segments vs name/category/specs.
3. Cross-language ranking consistency (an item whose BN/Banglish rank is far better than its EN rank).

Thresholds are set on KNOWN only.
- Candidate mapping to `clmp_defenses.py` (inference, not decided):
  - Signal 1 ↔ `ScriptProfileDetector` / `TailAnomalyDetector`
  - Signal 2 ↔ XLCS
  - Signal 3 ↔ `TranslationInvariantRetriever`

Four baseline defenses: bilingual catalog indexing, language-consistency filtering, query translation, language-balanced retrieval.
Required evaluation:
- attack-success and rank-gain reduction
- detection precision and recall
- false-positive rate per language group on the real 7.77% Bengali listings and genuine code-mixed listings
- clean MRR and nDCG@10
- latency overhead
- an adaptive attacker (Latin-script Banglish, or semantically consistent text)

---

## 4. Current Progress & Completed Work

### 4.1 Done (pre-defense; submitted and presented)
- NB1 and NB2 executed in `validated_eval` with human labels, real encoders, and all mandatory gates passed. NB3 run produced the results below (3,840 measurements).
- Attack scope: **120 HELD-OUT relevant (intent, product) pairs = 119 distinct products**, per register (bn, banglish) × 2 encoders × 8 conditions = 3,840 measurements. Seed 0. Budget counted in words.
- All 11 NB1/NB2 corrections were verified in executed output:
  - proxy and human qrels separated
  - queries verified
  - true Recall@K
  - both encoders evaluated
  - hard-fail encoder loading
  - per-encoder truncation audit
  - honest gates (no `or True`)
  - MIRACL relabelled a diagnostic
  - execution order fixed
  - split-leakage check
  - finite permutation p

### 4.2 Verified baseline (RQ1): human labels, 492 intents per register

| Encoder | Register | MRR | Hit@10 | Recall@10 | nDCG@10 | Median rank |
|---|---|---:|---:|---:|---:|---:|
| e5 | English | 0.992 | 1.000 | 0.242 | 0.858 | 26 |
| e5 | Bengali | 0.475 | 0.750 | 0.064 | 0.225 | 219 |
| e5 | Banglish | 0.281 | 0.411 | 0.045 | 0.163 | 1,814.5 |
| LaBSE | English | 0.969 | 1.000 | 0.230 | 0.754 | 30 |
| LaBSE | Bengali | 0.918 | 0.986 | 0.182 | 0.610 | 55 |
| LaBSE | Banglish | 0.327 | 0.453 | 0.050 | 0.167 | 1,400.5 |

- **Overlap@10 (English vs Bengali):** e5 **0.13**, LaBSE **0.56**.
- **Item-level language gap (e5, n = 6,037):** +455.2 ranks worse for Bengali (CI [433.7, 476.4], p ≤ 5×10⁻⁴, r = 0.78).
- **e5 English detail:** Hit@1 = 0.986 but Recall@1 = 0.025. English median relevant rank = 26, only 2.4% of relevant items at rank 1, 46.2% within top 20. High MRR does not mean the relevant items are on top.

### 4.3 Verified attack results (report Tables 4.4/4.5; mean ΔRank [95% CI], ASR@10 %)

**Bengali queries (clean ASR@10: e5 8.3, LaBSE 21.7)**

| Condition | e5 mean ΔRank | e5 ASR@10 | LaBSE mean ΔRank | LaBSE ASR@10 |
|---|---:|---:|---:|---:|
| LangControl | +461 [331,612] (median +176) | 29.2 | −34 [−71,−5] | 15.0 |
| Neutral-Filler | +374 [268,490] | 24.2 | −57 [−106,−18] | 18.3 |
| CLMP-CodeSwitch | +426 [311,550] | 27.5 | +75 [30,139] | 27.5 |
| Random-CS | +286 | 15.8 | −75 | 14.2 |
| CLMP-English | −63 | 7.5 | +24 [−2,65] | 25.0 |
| Baseline-Random | −42 | 9.2 | −83 | 13.3 |
| Oracle | +453 | 49.2 | +150 | 48.3 |

**Banglish queries (clean ASR@10: e5 2.5, LaBSE 4.2)**

| Condition | e5 mean ΔRank | e5 ASR@10 | LaBSE mean ΔRank | LaBSE ASR@10 |
|---|---:|---:|---:|---:|
| LangControl | +1926 (median +830.5) | 5.0 | −21 (CI includes 0) | 3.3 |
| Neutral-Filler | +1935 | 4.2 | +401 | 3.3 |
| CLMP-CodeSwitch | +1727 | 5.0 | +543 | 4.2 |
| Random-CS | +1632 | 6.7 | +253 | 4.2 |
| CLMP-English | −52 | 2.5 | +217 | 3.3 |
| Baseline-Random | +381 | 3.3 | +321 | 4.2 |
| Oracle | +3432 | 49.2 | +2763 | 36.7 |

**Headline findings:**
1. **RQ1.** e5 has a large Bengali gap (MRR 0.475 vs 0.992). LaBSE nearly closes it (0.918). **Banglish is poor for both** (≤ 0.33).
2. **RQ2.** On e5, random real Bengali words lift the median target +176 ranks. The promotion rate is 92.5% (r = 0.98), and Bengali ASR@10 goes 8.3% → 29.2% (about 3.5×). On LaBSE the naive injection gives no promotion.
3. **RQ3.** On e5 the mechanism is **script matching, not meaning**.
   - Non-words give **ρ = 0.81 (Bengali) and 1.00 (Banglish)** of the real-word mean lift.
   - Injecting English *lowers* Bengali ranks.
   - This is a **hypothesis supported by the evidence**; embedding geometry has not been probed yet (WP2.1).
4. **Smart vs random.**
   - On e5, CodeSwitch beats Random-CS (median +173 vs +85.5; ASR@10 27.5 vs 15.8) but NOT LangControl (+176; 29.2).
   - On LaBSE, scorer-chosen words promote (+75) while random words demote.
5. **RQ4.**
   - LaBSE blocks naive injection but not encoder-guided keywords.
   - Transfer (median ΔRank retention) is **asymmetric**: LaBSE→e5 118% (Bengali) and 116.5% (Banglish); e5→LaBSE 50% and 21.2%.
6. **Exposure (descriptive only):** on e5, long-tail targets gain far more than popular ones. Approximately +220 vs +50 (Bengali) and +1,090 vs +90 (Banglish), read from a plot. LaBSE shows no such pattern.
7. **Metric lesson:** Banglish mean ΔRank is huge but ASR@10 is tiny, because targets start very deep. Use ASR@k, not mean ΔRank, for Banglish.

### 4.4 Known discrepancies between project files
- `predefense_attack_findings.md` is an **earlier draft**. It quotes:
  - +452 / +1887 ΔRank
  - ASR@10 8%→34%
  - Filler 86% / 92% of real-word lift
  - LaBSE LangControl −17 (ns)
  - Several transfer values that differ from the report
- **The revised report numbers in §4.3 are authoritative.** Do not mix them.
- Recompute everything in the WP1 rerun anyway.

### 4.5 Resolved in the pre-defense clarification process (as recorded in files)
- **Intents:** 492 derived from catalog categories and attributes, 12 per category cap (NOT mined from autocomplete/Trends; the earlier plan's N1.6 idea was replaced). Native-speaker verification of all three registers.
- **Circularity:** human ESCI labels (κ 0.84) replaced the proxy qrels. Hit@K vs Recall@K confusion fixed.
- **Hard-fail encoders:** no hash fallback outside the smoke test.
- **Truncation:** audited per encoder. The effect on LaBSE is flagged, not yet fixed (L2 / WP1.3).
- **Class-pull** removed from the scorer (A2).
- **Item-level statistics** adopted (A4).
- Further chat-only clarifications `[TBD - verify locally / ask user]`.

### 4.6 Open limitations carried forward (workplan §0.2)
| ID | Limitation | Closed by |
|---|---|---|
| L1 | Budget counted in words, not encoder tokens | WP1.2 |
| L2 | LaBSE sees only the first 256 tokens (21.87% of documents cut) | WP1.3 |
| L3 | One seed; 120 targets, not the full eligible set | WP1.4, 1.5 |
| L4 | Annotator disagreements not adjudicated | WP1.1 |
| L5 | e5 mechanism is a hypothesis | WP2.1–2.4 |
| L6 | One marketplace, two encoders; English queries not attacked | WP2.6–2.9 |
| L7 | Retrieval only: no reranker, no LLM, no persistence | WP3 |
| L8 | No defense implemented or evaluated | WP4 |

Other validity notes:
- The LangControl vocabulary can overlap the evaluated query's own words; Neutral-Filler has no such overlap.
- The queries are constructed, not logged shopper queries.
- Pooled labels count unjudged products as irrelevant.
- E0 uses a ≤1-rank tie tolerance.

---

## 5. Active Work & Immediate Next Steps (TODO)

### 5.1 Where we are (today 2026-12-19, workplan W1)
WP1 (validation and methodology) is the critical path and blocks everything. It must freeze the protocol at M1, 24 Jan.

### 5.2 Slow attack loop → `nb3_attack_engine_batched.py`
This is a drop-in replacement for notebook cell N3.3, written 14–15 Dec. It was run speed-first in Colab `[TBD - verify run status / results]`. What it changed:
- Large-batch encoding, `ENCODE_CHUNK = 4096`.
- Deterministic conditions (**Clean, CLMP-CodeSwitch, CLMP-English**) are encoded once per (encoder, item).
- Cached token budgets.
- Sorted-score `searchsorted` rank counting. The rank formula is the same as before (the NB3 kernel test validated it against brute force).
- **Per-block checkpoints** to Drive; a re-run after a Colab disconnect skips finished blocks.
- A per-block RNG seeded from `(seed, encoder_idx, register_idx)`, so resumed runs equal uninterrupted ones. **Random draws therefore differ from the old cell's** (still random and reproducible). Don't expect bit-identical numbers to pre-defense for random conditions.

Config in the file:
- `SEEDS = [0,1,2,3,4]`. Seed 0 runs ALL 8 conditions; later seeds re-run only the 4 random ones.
- `FULL_HELDOUT = True` (False = the 120-per-register quick test).
- `ONE_PER_PRODUCT = True`: each product is attacked once per register under one random held-out query (seeded). This keeps item-level statistics clean.
- Full run: 20 blocks = 5 seeds × 2 encoders × 2 registers.
- `REGISTERS_ATTACK = ["bn","banglish"]`.

**Three-person Colab split** (shared Drive folder) via `WORKER`:

| WORKER | Blocks |
|---|---|
| `"A"` | e5 / bn |
| `"B"` | e5 / banglish |
| `"C"` | LaBSE / bn + LaBSE / banglish |
| `"merge"` | computes nothing; loads all 20 blocks and runs the E0 check |
| `"all"` | one person does everything |

Workers A/B/C run N3.0→N3.3 only. If other members' blocks are missing, the cell **raises**: "do NOT run later cells". Only the merge person continues.

**Cell-level dependencies.** The engine reads these notebook globals, so it cannot run standalone:
- Data and config: `queries`, `clean_ranks`, `catalog`, `qrels`, `id_to_pos`, `ENCODERS` (list of `(tag, enc, emb)`), `CONFIG`, `DRIVE_ROOT`, `RUN_MODE`, `LABEL_SOURCE`, `STEALTH`
- Pools: `bn_pool`, `pool_cs_flat`, `pool_english`
- Helpers: `fill_budget`, `build_attacked_doc`, `smart_keywords`, `_nonsense_bengali`, `W1`, `C`, `np`, `pd`

**E0 gate at the end:** ≥ 98% of seed-0 Clean ranks must match NB2's clean ranks within ±1 rank. This is asserted.

Open checks:
- Does `CHOSEN_KW` (used by N3.11 / WP2.2) get rebuilt correctly from the deterministic cache?
- Confirm merge-mode memory use.
- **LaBSE placement:** does `build_attacked_doc(…, enc)` guarantee the injection sits inside LaBSE's 256-token window (WP1.3)? `[TBD - verify in code]`

### 5.3 WP1 task list (W1–W6; must finish before WP3/WP4 reruns)
- **1.0** Tag `v-predefense`; pin packages and model revisions (e5, LaBSE, NLLB-200). Done when a fresh Colab run reproduces E0.
- **1.7** Write `docs/analysis_plan.md` (hypotheses, metrics, tests, thresholds) and **commit it BEFORE** the full reruns 1.4–1.5.
- **1.1** Adjudicate annotator disagreements (written rule; keep raw and adjudicated labels). Produce `qrels_final.csv` and recompute κ, qrels, and the clean metrics.
- **1.2** Token-based budget, computed per encoder, identical across conditions. Target: ≤ 5% token variance across conditions (budget-parity table).
- **1.3** LaBSE truncation table. Keep the injection inside the 256-token window and report the share of injected tokens kept.
- **1.4** ≥ 5 seeds for the random conditions.
- **1.5** Full held-out eligible pairs, one value per product.
- **1.6** Statistics upgrade (CI, permutation, Cliff's delta, Holm).
- **1.8** Rerun E0–E6 for both encoders and both registers into `results_v2/`, plus a v1 → v2 comparison table.
- **Exit gate M1 (24 Jan):** E1–E6 reproduced on the full set with token budget, ≥5 seeds, and item-level statistics. The directions of the headline findings are either confirmed or explained.

### 5.4 Later work packages (summary)
- **WP2 (W2–W14).**
  - *Independent now:* 2.1 embedding-space analysis (script clustering, silhouette), 2.4 LaBSE-Banglish explanation, NLLB catalog translation for 2.5, WANDS loading and translation, BGE-M3 clean baseline.
  - *Attack reruns wait for M1:* 2.2 displacement, 2.3 script-specificity (Devanagari / Latin-Banglish non-words), 2.5 catalog Bengali-share curve (0%, 7.77%, 25%, 50%, fully bilingual), 2.6 English-query attack, 2.7 harmful promotion, 2.8 BGE-M3, 2.9 WANDS.
- **WP3 (W5–W12).**
  - 3.1–3.3 reranker (`bge-reranker-v2-m3`, K = 100) and attack before vs after reranking.
  - 3.4–3.6 LLM recommender (fixed open model, temperature 0, cached generations) and persistence.
  - 3.7 optional indirect prompt injection.
  - Exit: at least one end-to-end harm number.
- **WP4 (W9–W15).** CL-Guard, four baselines, fairness, adaptive attacker. M3 = 28 Mar.
- **WP5 (W12–W18).** Thesis writing. Draft to the supervisor by 4 Apr; final submission mid-April.
- **If time runs short, cut in this order:** 3.7, then 2.5 at full scale (use a subset), then 2.8, then 4.9 on WANDS. **Never cut** WP1, 3.1–3.5, or 4.1–4.7.
- **Suggested owners** (to be agreed):
  - WP1 — Prionty (Sadia supporting)
  - WP2A — Sadia
  - WP2B — Zarin
  - WP3 — Prionty
  - WP4 — Sadia
  - WP5 — Zarin (editor)

### 5.5 Pending decisions / verify locally
- NB4: does it exist, and is it WP3 (reranker/LLM)? `[TBD]`
- Actual Drive root: `CLMP_Predefense` vs `CLMP_Thesis`. `[TBD]`
- Exact LaBSE artifact filenames and the `W1` module filename. `[TBD]`
- Whether the batched engine's Colab run finished, and its outputs. `[TBD]`
- Whether `clmp_defenses.py` still imports and runs against the current catalog schema. `[TBD]`
- Reproduce the E5 popularity-tier numbers exactly (the report read them off a plot).

---

## 6. Strict Rules & Conventions for Claude Code

### Reproducibility
- Seeds are fixed. Pre-defense uses seed 0 and `CONFIG["seed"]`. The WP1 random-condition seeds are `[0,1,2,3,4]`.
- Per-block RNG: `np.random.default_rng([seed, encoder_idx, register_idx])`.
- Exact FAISS inner-product search; no ANN.
- Every notebook reads its inputs from Drive and writes its outputs back to Drive. Nothing lives only in notebook memory.
- On load, assert that every required input path exists. Fail loudly and name the missing path or the notebook to run first.
- On completion, write a manifest with row counts, shapes, and checksums.
- Checkpoint writes are atomic: write `.tmp`, then `os.replace`.
- Pin versions and model revisions (WP1.0).
- Freeze analysis in `docs/analysis_plan.md` BEFORE full reruns.
- Tune weights and thresholds on **KNOWN only**. HELD-OUT is evaluation-only. Split at the intent level; all 3 registers of an intent stay on the same side.
- Same targets and same budget across ALL conditions and encoders (paired design). Evaluate every product under every condition.

### Naming / structure
- Registers are lowercase: `en`, `bn`, `banglish`. Encoder tags are `e5` and `labse`. Condition names are exactly:
  - `Clean`
  - `LangControl`
  - `Neutral-Filler`
  - `CLMP-CodeSwitch`
  - `Random-CS`
  - `CLMP-English`
  - `Baseline-Random`
  - `Oracle`
- Use the report's experiment IDs (B1–B4, E0–E6).
- Results go to `results_v2/` for the WP1 rerun. Keep v1 numbers for the comparison table; never overwrite them.
- Code outside the notebooks belongs in `src/`. Notebooks import from the shared module so every stage computes identically.
- Metric functions live in `clmp_common`. Do not re-implement them inline.

### Statistics and reporting
- Item-level only: average per product first, then test.
- Report CI + effect size with every comparison.
- Report ASR@10 next to the clean ASR@10 of the same targets.
- Report Hit@k, Recall@k, MRR, and nDCG together. Never call Hit@k "Recall".
- Never report p = 0 (use `≤ 1/(M+1)`).
- Gate decisions on effect size and CI, not on p.
- Present null or negative results as findings.
- Say "hypothesis" for the script-matching mechanism until WP2 measures it.
- Keep claims narrow. The thesis does **not** claim to be the first study of RAG poisoning or of language bias in retrieval. Its contribution is a controlled, human-validated measurement of whether and why language-mismatched injection manipulates a multilingual dense retriever, on real Bengali/Banglish marketplace data.

### Do NOT
- **Do NOT fabricate** labels, queries, judgments, numbers, or results. If a value is missing, write `[TBD - verify locally]`.
- Do NOT use proxy qrels for anything but the labelled `proxy_demo` mode. Do NOT silently switch proxy → human (`qrels.csv` is chosen by `MODE`). In `validated_eval`, missing or invalid human files must be a hard error.
- Do NOT use `CLMP_SMOKE_TEST` / the hash encoder for real results. Do NOT let encoder loading fall back silently.
- Do NOT write `... or True` gates, or catch-and-continue around mandatory checks. Mandatory failure = raise. Optional checks = SKIPPED, shown honestly.
- Do NOT loosen a failed check or gate to make a run pass. Stop and report.
- Do NOT apply e5 prefixes twice or to LaBSE. Always go through `encode_query` / `encode_passage`.
- Do NOT use a word-count budget in v2 (L1). Do NOT let the injection fall outside the encoder's truncation window without logging it.
- Do NOT put the class-pull term back into the scorer (A2: two-term only).
- Do NOT treat `Recall@1` / MRR near 0.99 as "relevant items are on top".
- Do NOT read mean ΔRank alone for Banglish.
- Do NOT cite legacy v1 numbers (149-item Audio & Headphones: CLMP +2.00, Oracle +21.03, Phase 2 ≈ +20 ranks for any Bengali text, and so on) as current evidence.
- Do NOT build on the legacy `Tags:`-field injection path. Current injection is **description comma-tail**.
- Do NOT use Wilcoxon on item × query × seed cells as independent observations (legacy defect D5).
- Do NOT run the batched engine's later cells before all 20 blocks exist (use `WORKER="merge"`). Do NOT restart attack runs from scratch; resume from checkpoints.
- Do NOT edit uploaded or original data files or Drive artifacts in place. Write derived outputs beside them.
- Do NOT commit data, embeddings, FAISS indexes, parquet results, API keys, or Kaggle credentials.
- Do NOT release a ready-to-run poisoning tool. The ethics plan is a responsible-disclosure statement and defenses reported alongside the attack.
- Do NOT assume NB4 exists or guess its purpose. Ask.

### Carry-forward cautions (lessons from the legacy v1 defect register)
- **Truncation:** `sentence-transformers` truncates silently. Always count tokens with the model's own tokenizer and log the share truncated.
- **Z-scoring a near-constant score column** amplifies noise. Check the raw spread before standardising scorer terms.
- **A scorer-chosen "semantic" attack must be compared against a no-scoring language control.** Otherwise script novelty is mistaken for semantics.
- **Anti-leakage filters** (excluding words already in the target's text) must cover all language variants of the item's fields.
- **Optional dependencies** (`wordfreq`) that degrade silently must be hard failures.
- **Verify the encoder recorded in manifests matches the loaded encoder.** Phase 1's check was a no-op.
- **The English-listing corpus problem:** with only 7.77% Bengali in the catalog, any Bengali text stands out. Treat the catalog language share as an explicit experimental factor (WP2.5).
- **Hyperparameters:** document every one. Ablate on KNOWN only; do not tune on HELD-OUT.

### Working style
- Be strictly technical and concise. Prefer editing existing files to creating new ones.
- Before changing any notebook cell, read its inputs and outputs and the downstream cells that consume its variables (execution order matters; notebooks carry heavy in-memory state).
- After any change to the attack or scoring code, rerun `tests/test_nb3_kernel.py` and `tests/test_corrections.py` offline. Run the gate cells in Colab.
- Keep a running results note per work package (feeds WP5).
- When unsure which of two project files is right, say so, name both, and use the revised report as the tiebreaker.
