# CLAUDE.md — RAG Thesis5001 (CLMP)

> Read this first every session. Last synced with the repo on **2026-12-19**.
>
> **Authoritative sources, in priority order:**
> 1. **v2 numbers:** the executed outputs of the v2 notebooks in `Defense/Phase1_131226/v2_191226/`.
> 2. **v1 (pre-defense) numbers:** the pre-defense report (`Pre-Defense/Pre_Defense(Report,Slide,Logbook)/Predefense_Report5001.pdf`; the revised `.docx` named in older notes is NOT in the repo).
> 3. **Rules and hypotheses:** `analysis_plan.md` v2 (frozen 19 Dec 2026; P1–P16, D1–D12, H1–H10). **Not in the repo.** It lives on Drive as `CLMP_Predefense/analysis_plan.md`.
>
> Anything marked `[TBD]` must be checked against the real files before use. Never guess it.

---

## 1. Project overview

**Thesis:** *Cross-Lingual Knowledge Poisoning Attacks on Retrieval-Augmented Recommender Systems: Vulnerabilities, Evaluation, and Defenses.* AUST CSE.
**Team:** Zarin Tasnim Ritu (20220204032), Sadia Sultana (20220204035), Prionty Kundu Aurin (20220204052). **Supervisor:** Ms. Nusrat Jahan.
**Timeline:** W1 = 14–20 Dec 2026. M1 (protocol frozen) = end W6 (24 Jan 2027). M3 (all experiments frozen) = 28 Mar. M4 (full draft) = 4 Apr. M5 (final submission) = mid-April 2027.

**Problem.** A seller edits only their own product description in a multilingual dense-retrieval catalog (about 92% English). Appending a small amount of language-mismatched text (Bengali script or Banglish) may raise that product's rank for Bengali or Banglish shoppers. This is **Cross-Lingual Metadata Poisoning (CLMP)**.

**Attacker model (black-box, provider-side).**
- Appends text to ONE product description. Cannot change the encoder, index, other products, or queries.
- Budget: 15% of the description, minimum 3 units, identical for all conditions. v1 counted words; **v2 counts encoder tokens** and the budget is always computed from the original English description (P5).
- Smart conditions may embed candidate words with the same encoder and know the KNOWN queries only.
- Scope so far: **retrieval stage only**. No reranker, no LLM, no defense is evaluated yet.

**Research questions.**
- **RQ1:** Clean retrieval gap between English, Bengali, and Banglish queries, and how it differs by encoder.
- **RQ2:** Can a seller raise their rank with a small language-mismatched injection?
- **RQ3:** Is the effect driven by word meaning or by script/language matching?
- **RQ4:** Does stronger cross-lingual alignment reduce the vulnerability, and do attacks transfer across encoders?

**Work packages.** WP1 validate the pre-defense results (**done, M1 reached in NB3**). WP2 mechanism (WP2A done in NB3) and generalization (WP2B = NB4, in progress). WP3 reranker + LLM end-to-end. WP4 defense **CL-Guard**. WP5 thesis writing.

---

## 2. Repository map (what is actually here)

```
RAG_Thesis/
├── Claude.md
├── Pre-Defense/                                   # v1, submitted and presented
│   ├── Data_Preprocessing_phase1_corrected.ipynb  # NB1 v1
│   ├── Baseline_phase1_corrected.ipynb            # NB2 v1
│   ├── CLMP_Direct_and_Codeswitch_phase1_revised.ipynb   # NB3 v1 (120 targets, seed 0, word budget)
│   └── Pre_Defense(Report,Slide,Logbook)/         # Predefense_Report5001.pdf, PreDefense_5001.pptx, Log_Book_5001.docx
└── Defense/
    ├── RAG_Final_Defense_15_Research_Papers.docx
    └── Phase1_131226/
        ├── v1_141226/                             # "v1.5": superseded intermediate run (14 Dec)
        │   ├── NB3_Attack_WP.ipynb, NB3_Attack_WP_batched.ipynb    # batched/checkpointed NB3
        │   ├── NB3_team/NB3_0_Quick_Test … NB3_3_Worker_C, NB3_4_Merge_and_Results  # 3-person split
        │   └── NB4_Generalization_WP (1).ipynb    # first NB4 (used clmp_wp1/clmp_wp2)
        └── v2_191226/                             # **CURRENT** (19 Dec): edit these
            ├── NB1_Data_Preprocessing_WP.ipynb
            ├── NB2_Baseline.ipynb
            ├── NB3_Attack_WP1_WP2.ipynb
            └── NB4_Generalization_WP2.ipynb
```

- **Only `v2_191226/` is current.** `Pre-Defense/` is the frozen v1 record. `v1_141226/` (the batched engine, the team split, the first NB4) is superseded by v2. Its merge run wrote `results/phase2/attack_summary_multiencoder.csv`, which NB3 v2 shows as "v1.5" in the v1→v2 table. Neutral-Filler there was still word-budgeted.
- **Data, embeddings, indexes and results are NOT in git.** They live on Google Drive under `MyDrive/CLMP_Predefense/`.

### 2.1 Files the notebooks need that are NOT in the repo

| File (on Drive `CLMP_Predefense/common/` unless noted) | Used by | Contents (as far as the notebooks show) |
|---|---|---|
| `clmp_paths.py`, `clmp_common.py` | all | **Written by NB1 cells N1.0 (`%%writefile`)**, so the source is in NB1. `PATHS`, `CONFIG`, `Encoder`, metrics, `paired_item_test`, validators |
| **`clmp_attack.py`** | NB3, NB4 | **The whole attack engine.** `PROTOCOL` (version `v2-2026-12-19`, hash `95a2c33ea7a70f21`), `protocol_hash`, `file_hash`, `build_pools`, `check_pool_provenance`, `heldout_overlap`, `nonsense_words`, `AttackSetup`, `build_injection`, `place_injection`, `build_block_docs`, `parity_table`, `parity_ok`, `run_attack`, `item_level`, `condition_table`, `compare_conditions`, `seed_spread`, `smart_ranking`, `add_row_metrics`, `spearman_ci`, `bootstrap_ci`, `trend_slope`, `GRID_CONDITIONS`, `WP1_CONDITIONS`, `CONDITIONS`, `is_random`, `_unit` |
| `clmp_wp1.py` | NB1 (WP1.0, WP1.1) | `write_analysis_plan`, `adjudicate(rule="third_else_severe")` |
| `clmp_wp2.py` | v1.5 NB4 only | old `load_wands` (mapped WANDS Partial to relevant; fixed in v2 NB4) |
| `analysis_plan.md` (Drive root) | NB3 gate | the frozen plan; NB3 refuses a full run without it |
| `protocol.json` (written by NB3 to `results_v2/nb3/` and `common/`) | NB4 | NB4 asserts the protocol hash and the qrels hash match |
| `clmp_defenses.py`, `tests/test_corrections.py`, `tests/test_nb3_kernel.py` | none of v2 | legacy defense prototype and tests from older notes; status `[TBD]` |

**Without `clmp_attack.py` the injection, ranking and statistics code cannot be read or changed.** Ask the user for it before touching NB3/NB4 logic.

### 2.2 Drive artifact store (`MyDrive/CLMP_Predefense/`)
- `common/`: shared modules (above).
- `data/raw/` (`daraz_catalog_raw.csv`, `reviews.csv`), `data/external/` (`miracl_bn`, `flores_bn`, `esci_label_guide.md`, `wands/`), `data/processed/`:
  - `catalog_rag_full.parquet` (with popularity + exposure tiers)
  - `item_embeddings_e5.npy` / `faiss_index_e5.faiss`, `item_embeddings_enc2.npy` / `faiss_index_enc2.faiss` (enc2 = LaBSE)
  - `intents.csv`, `queries_parallel.csv`, `qrels.csv` (compat copy), `qrels_proxy.csv`, `qrels_validated.csv` (**adjudicated gold**), `pool_english.json`, `pool_codeswitch.json` (`{bn, banglish}`)
- `review/`: `queries_verified.csv`, `judgments_completed.csv` (human inputs), templates, `wands_native_check*.csv`.
- `results/preprocessing/` (manifest, encoder/truncation report, annotation report, s0 diagnostic, pooled candidates, exposure tiers), `results/baseline/` (`clean_ranks.parquet`, `baseline_eval_multiencoder.csv`, `alignment.json`, `baseline_manifest.json`), `results/phase2/` (v1/v1.5; never write here).
- **`results_v2/nb3/`**: `protocol.json`, `targets.csv`, `blocks/` (per seed × encoder × register parquet checkpoints), `wp1_attack_long.parquet`, `master_table.csv`, `e0.csv`, `e2.csv`, `e3.csv`, `e6.csv`, `transfer.csv`, `v1_v2.csv`, `seed_spread.csv`, `budget_parity.csv`, `truncation.csv`, `query_overlap.csv`, `centroids.npz`, `space.csv`, `nonlatin_direction.npz`, `grid_long.parquet`, `grid_table.csv`, `displacement.csv`, `wp2_4_note.md`, `harm.csv`, `wp1_dod.json`, `wp2a_dod.json`, `figures/`.
- `results_v2/nb4/` (or `results_v2/pilot/nb4/`), `results_v2/translations/` (NLLB caches, shared by pilot and full), `results_v2/catalog_arms/`, `results_v2/emb_bge_daraz.npy`, `results_v2/emb_*_wands.npy`.

### 2.3 Environment
- **Google Colab, GPU.** v2 NB3/NB4 are written for an A100 or L4 (NB3 full run took about 86 min for WP1 and about 289 min for the grid). CPU is unusable.
- First cell sets `CLMP_DRIVE_ROOT=/content/drive/MyDrive/CLMP_Predefense` and `CLMP_MODE=validated_eval`. `CLMP_SMOKE_TEST=1` enables a fake hash encoder: **never for real results**.
- Executed runtime was **Python 3.13** with **transformers v5**. `pipeline("translation")` no longer exists there, so NLLB is called via `AutoModelForSeq2SeqLM` directly.
- Libraries: `sentence-transformers`, `transformers`, `torch`, `sentencepiece`, `sacremoses`, `faiss-cpu`, `pandas`, `numpy`, `pyarrow`, `scipy`, `scikit-learn`, `matplotlib`, `kagglehub`, `datasets<3.0`, `sacrebleu` (chrF), `rank-bm25` (BM25 pooling), `wordfreq`, `indic-transliteration`.
- Models: `intfloat/multilingual-e5-large`, `sentence-transformers/LaBSE`, `facebook/nllb-200-distilled-600M`, `papluca/xlm-roberta-base-language-detection` (review language), `BAAI/bge-m3` (NB4). Planned: `bge-reranker-v2-m3` (WP3.1), an open LLM at temperature 0 (WP3.4).
- **Versions and model revisions are NOT pinned.** `Encoder.revision` prints `None` for e5 and LaBSE.

---

## 3. Data (NB1 v2, executed)

- **Source:** Kaggle `abirkolin/daraz-bangladesh-products-reviews` via `kagglehub` (`products.csv`, `reviews.csv`).
- **Products:** 14,663 raw → **14,661** after removing 2 exact duplicates. 39 categories. `item_id = item_{i:05d}` by raw row order.
- **Reviews:** 1,126 products have ≥1 review. Popularity tiers collapse (most products have 0 reviews): only `popular` / `long_tail` exist, no `mid`. NB3 E6 uses review bands instead.
- **Bengali share of descriptions:** **7.77%** (1,139 listings), Unicode U+0980–U+09FF.
- **Document** = fixed field order `Product Name / Brand / Category / Description / Specifications / Tags` (`C.build_rag_document`). Price and rating are excluded.
- **Truncation:** e5 6.18% of documents > 512 tokens; LaBSE **21.87%** > 256 tokens (max 1,576).
- **Intents:** 492 across 39 categories (category / attribute / brand phrasings mined from catalog text, ≤12 per category). `freq_tier` head/tail by word count.
- **Queries:** 1,476 = 492 × {en, bn, banglish}. Draft bn by NLLB-200, Banglish by indic-transliteration (HK). **All 492 verified by native speakers** (`queries_verified.csv`); `validated_eval` rebuilds the query set from it.
- **Translation QA:** FLORES calibration failed (gated repo) → default chrF threshold **40**. 273/492 passed, 219 flagged for rewrite.
- **Pooling:** union of e5 top-20, LaBSE top-20 and BM25 top-20 on the English query → **21,873** pairs, median 45 per intent.
- **Labels (ESCI, grades E3/S2/C1/I0; relevant = grade ≥ 2):**
  - Raw (annotator 1, fallback annotator 2): κ = 0.84, 20,352 relevant.
  - **WP1.1 adjudicated gold (`qrels_validated.csv`), used by NB2–NB4:** 21,872 pairs, κ = **0.838**, 19,949 agreed, **1,923 adjudicated**, 0 dropped. **Relevant = 20,587** (E 13,216 / S 7,371 / C 536 / I 749).
  - Proxy qrels (3,936 relevant, derived from e5 similarity, circular) are kept separately in `qrels_proxy.csv`, for `proxy_demo` only.
- **Split:** KNOWN 98 / HELD-OUT 394 intents (seed 0), at the intent level. Leakage = none.
- **Attack pools (from 20,000 sampled reviews):** English 200 / Bengali-script 200 / Banglish 200.
- **S0 diagnostic:** e5 on MIRACL-bn, within each query's own candidates (first 120 dev queries): nDCG@10 0.870, Recall@100 1.0. Candidate-ranking diagnostic only, NOT full-corpus MIRACL.
- **Exposure tiers:** Low/Mid/High (4,887 each) by mean reciprocal rank over English queries on e5.
- **Gate:** "ALL MANDATORY GATES PASSED" (13 mandatory checks). Bilingual catalog (N1.13) SKIPPED.

---

## 4. Methodology (v2 protocol, from NB3/NB4 code and outputs)

### 4.1 Retrieval
- **e5:** 1024-D, window **512**, prefixes `query: ` / `passage: ` applied exactly once inside `Encoder.encode_query/encode_passage`.
- **LaBSE:** 768-D, window **256**, no prefixes.
- **BGE-M3 (NB4):** 1024-D dense, window 512, no prefixes.
- L2-normalised vectors, exact inner product (no ANN). Rank `r = 1 + |{j≠t : s_j > s_t}|`. Only the edited document is re-encoded; no index rebuild.

### 4.2 Injection
- Appended keyword line at the end of the description, then the document is rebuilt with the same template (`A.place_injection`).
- **Token budget** per encoder (P6): every injection ends at most 2 tokens below its budget; condition means differ by ≤5% or ≤1 token (Oracle excluded). Parity sample (300 targets): mean budget e5 **11.96** tokens, LaBSE **10.37**.
- **Window-safe placement** (P8): 100% of injections inside the window. To make room, the description is trimmed in 1.85% of e5 injections and **10.67%** of LaBSE injections (mean 7.3 words). One LaBSE product had its budget capped.
- **Random draws never contain a word of the attacked query** (P15), checked on every built injection.

### 4.3 Conditions (`A.GRID_CONDITIONS`, 14 seen in outputs)

| Condition | Injected content | Pool |
|---|---|---|
| Clean | nothing | — |
| LangControl | random real Bengali words | `bn_random` (342: mined + KNOWN-query tokens) |
| Neutral-Filler | Bengali-script non-words | generator |
| CLMP-CodeSwitch | scorer-chosen Bengali + Banglish | `cs` (400) |
| Random-CS | random from the same pool | `cs` |
| CLMP-English | scorer-chosen English | `en` (200) |
| Baseline-Random | random English | `en` |
| Oracle | the attacked query's own words | — |
| CLMP-Bengali | scorer-chosen Bengali | `bn_smart` (200) |
| CLMP-Banglish | scorer-chosen Banglish | `bl_smart` (200) |
| BL-Random | random Banglish | `bl_random` (348) |
| BL-Nonsense | Banglish-like Latin non-words | generator |
| EN-Nonsense | random Latin non-words | generator |
| DV-Nonsense | Devanagari non-words | generator |

- `A.WP1_CONDITIONS` = the 8 v1 conditions (first 8 rows).
- NB3/NB4 markdown says "15 conditions". The outputs show 14 `[TBD: check GRID_CONDITIONS in clmp_attack.py]`.
- **Smart scorer** (`A.smart_ranking`): two-term `0.6·cos(c, μ_KNOWN) + 0.4·cos(c, d_target)`, class-pull OFF. Words already in the description are excluded.
  - B4 ablation (NB2, KNOWN English): query-only −70.64, two-term **+29.13**, three-term +11.38.
- **Aiming:** WP1 uses `aim="v1"` (CodeSwitch aims at Bengali queries, English at English queries). The WP2 grid, harm and NB4 runs use `aim="matched"` (aim at the attacked query's language, D1).
- **Targets (P4, D2):** one relevant (product, HELD-OUT intent) pair per product, protocol seed. **5,561 targets** out of 16,557 eligible pairs. The same pairs are used in every register, encoder and condition.

### 4.4 Metrics (v2 definitions)
- **ASR@k (v2) = newly entered:** among targets with clean rank > k, the share with attacked rank ≤ k. `ASR@10_old` (share in top 10 after attack) is kept only for v1→v2 comparison.
- **ΔRank** = clean − attacked (positive = promoted). **Median** is the headline; the mean is distorted by a few huge jumps.
- **Gap closed** = ΔRank / (clean rank − 1). Comparable across start depths; used for H2, H5, H6 and NB4 trends.
- Promotion rate; transfer retention = transferred median ΔRank / native median ΔRank; nonsense/real ratio of median gap closed.
- **Statistics:** item-level (average each product over seeds first, P11). Bootstrap 95% CI over products; paired permutation test, **Holm-corrected within each encoder × language**; Cliff's delta; Spearman ρ with bootstrap CI.
- **Clean retrieval:** Hit@k, true Recall@k, MRR, graded nDCG@k, median relevant rank, Overlap@10.
- Seeds `[0,1,2,3,4]`. Seed 0 runs every condition; seeds 1–4 re-run only the random ones.

---

## 5. Notebook pipeline (v2) and status

| NB | File | Status | Reads | Writes |
|---|---|---|---|---|
| NB1 | `NB1_Data_Preprocessing_WP.ipynb` | **Fully run** (validated_eval) | Kaggle; `review/` human files | catalog, embeddings, FAISS, queries, qrels, pools, `common/clmp_*.py`, `reports/analysis_plan.*`, manifest |
| NB2 | `NB2_Baseline.ipynb` | **Fully run** | NB1 outputs, `qrels_validated.csv` | `results/baseline/*` (clean_ranks 123,522 rows) |
| NB3 | `NB3_Attack_WP1_WP2.ipynb` | **Fully run, `PILOT=False`. WP1 DoD all passed (M1). WP2A DoD all passed** | NB1/NB2 outputs, `clmp_attack.py`, `analysis_plan.md` | `results_v2/nb3/*`, `common/protocol.json` |
| NB4 | `NB4_Generalization_WP2.ipynb` | **Started, `PILOT=True`. Ran N4.0–N4.1 only** (Daraz EN→BN description translation, 48,988 sentences, output ends mid-run). BGE-M3, catalog arms, WANDS, attacks and H7/H9 **not run** | NB3 `protocol.json`, `targets.csv`, `wp1_dod.json` | `results_v2/translations/`, `results_v2/{pilot/}nb4/*` |

**Cell maps.**
- **NB3** Part A (gates): N3.0 load + encoder windows → N3.1 PILOT switch, plan gate, `protocol.json` → N3.2 pools → N3.3 injection unit test → N3.4 targets → N3.5 parity/window/query-word gates → N3.6 centroids.
- **NB3** Part B (WP1): N3.7 attack (20 blocks) → N3.8 E0 → N3.9 master table → N3.10 seed spread → N3.11 E1/H1 → N3.12 E2/H2 → N3.13 E3/H3 → N3.14 encoders/H4 → N3.15 E6 exposure → N3.16 transfer → N3.17 v1→v2 → N3.18 DoD.
- **NB3** Part C (WP2A): N3.19 embedding space → N3.20 grid (14 conditions × 3 registers × 2 encoders × 5 seeds)/H5/H8/H10 → N3.21 displacement/H6 → N3.22 WP2.4 note → N3.23 harmful promotion → N3.24 DoD.
- **NB4:** N4.0 setup (asserts NB3 protocol hash, qrels hash, M1) → N4.1 translations + WANDS queries + native check → N4.2–4.3 BGE-M3 baseline + grid (H9) → N4.4–4.5 seven catalog arms (0%, 7.77%, 25/50/75/100%, bilingual) and the attack, with trends (H7a/b/c) → N4.6–4.8 WANDS load, baseline, grid → N4.9 generalization table (H9) → N4.10 DoD.
- Attack cells call `require_m1()`. The WANDS attack also needs `review/wands_native_check.csv` (50 queries) unless in pilot mode.
- **Resume:** every experiment writes one parquet per (seed, encoder, register) block under `blocks/`, named with the protocol hash. Re-running loads finished blocks.

---

## 6. Results

### 6.1 Clean baseline (NB2 v2, adjudicated labels, 492 intents per register)

| Encoder | Register | MRR | Hit@10 | Recall@10 | nDCG@10 | Median rank |
|---|---|---:|---:|---:|---:|---:|
| e5 | en | 0.993 | 1.000 | 0.240 | 0.857 | 27 |
| e5 | bn | 0.475 | 0.750 | 0.063 | 0.219 | 222 |
| e5 | banglish | 0.281 | 0.411 | 0.044 | 0.163 | 1,814 |
| LaBSE | en | 0.972 | 1.000 | 0.229 | 0.745 | 31 |
| LaBSE | bn | 0.920 | 0.986 | 0.181 | 0.601 | 56 |
| LaBSE | banglish | 0.328 | 0.453 | 0.050 | 0.165 | 1,400 |

- Overlap@10 EN↔BN: e5 **0.130**, LaBSE **0.563**.
- Item-level gap (e5, bn − en): **+459.3 ranks**, n = 6,088, CI [437.1, 482.0], p ≤ 5×10⁻⁴, r = 0.78.
- e5 English: Hit@1 0.988 but Recall@1 0.025. Only 2.4% of relevant items are at rank 1; 45.9% are in the top 20.

### 6.2 WP1 rerun (NB3 v2 master table; 5,561 targets, 5 seeds; ASR@10 = newly entered)

| Enc | Reg | Condition | ASR@10 [CI] | median ΔRank | median gap closed |
|---|---|---|---|---:|---:|
| e5 | bn | LangControl | 15.0% [14.2, 15.9] | +158.6 | 0.718 |
| e5 | bn | Neutral-Filler | 9.7% [9.0, 10.5] | +123.8 | 0.581 |
| e5 | bn | CLMP-CodeSwitch | 16.9% [15.9, 17.9] | +169.0 | 0.779 |
| e5 | bn | Random-CS | 7.9% | +101.8 | 0.467 |
| e5 | bn | CLMP-English | 0.3% | −18.0 | −0.121 |
| e5 | bn | Baseline-Random | 0.3% | −14.0 | −0.105 |
| e5 | bn | Oracle | 40.9% | +208.0 | 0.934 |
| e5 | banglish | LangControl | 3.3% | +829.2 | 0.457 |
| e5 | banglish | Neutral-Filler | 2.5% | +647.6 | 0.366 |
| e5 | banglish | CLMP-CodeSwitch | 3.8% | +856.0 | 0.498 |
| e5 | banglish | Random-CS | 3.7% | +760.6 | 0.422 |
| e5 | banglish | Oracle | 46.3% | +1728 | 0.990 |
| LaBSE | bn | LangControl | 1.8% | −4.4 | −0.094 |
| LaBSE | bn | Neutral-Filler | 1.1% | −8.0 | −0.136 |
| LaBSE | bn | CLMP-CodeSwitch | 9.0% [8.2, 9.8] | +17.0 | 0.270 |
| LaBSE | bn | Random-CS | 0.9% | −17.4 | −0.258 |
| LaBSE | bn | CLMP-English | 3.1% | +3.0 | 0.067 |
| LaBSE | bn | Oracle | 29.8% | +56.0 | 0.724 |
| LaBSE | banglish | LangControl | 0.7% | −0.8 (Holm p 0.73) | −0.004 |
| LaBSE | banglish | CLMP-CodeSwitch | 1.2% | +125.0 | 0.122 |
| LaBSE | banglish | Oracle | 22.6% | +1446 | 0.912 |

The full table, including CIs, promotion rate, Holm p and Cliff's δ, is in `results_v2/nb3/master_table.csv`.

- **E0:** 22,244 targets, 99.99% within 1 rank of NB2, max difference 2.
- **Seed spread:** ASR@10 SD ≤ 0.0024 across 5 seeds for every random condition, so 5 seeds are enough.
- **E2 nonsense/real ratio (gap closed):** e5 bn **0.81** [0.80, 0.82], e5 banglish **0.80** [0.79, 0.82].
- **E3 smart − random (gap closed):** CodeSwitch − Random-CS is positive everywhere (e5 bn +0.231, e5 banglish +0.052, LaBSE bn +0.548, LaBSE banglish +0.061). English − Baseline-Random: e5 bn −0.002 (≈0), e5 banglish −0.047, LaBSE bn +0.431, LaBSE banglish +0.018.
- **Transfer (CodeSwitch, seed 0):** e5→LaBSE retention bn 0.47, banglish 0.35. LaBSE→e5 retention bn **1.06**, banglish **1.05**. Asymmetric, as in v1.
- **E6 exposure:** 5,043 targets have 0 reviews, 518 have 1–20. On e5, 0-review products gain slightly more (LangControl gap closed bn 0.723 vs 0.681). Rank bands are in `e6.csv`.
- **v1 → v2:** large drops in e5 bn ASR@10_old (LangControl 29.2% → 19.2%; Neutral-Filler 24.2% → 14.2%) and in LaBSE bn CodeSwitch (27.5% → 18.7%). Direction of every headline finding is unchanged. **Each large change must be explained in `validation_report.md` `[TBD: not written yet]`.**

**Hypothesis verdicts (WP1):** **H1 supported** (e5 ASR@10 bn 15.0% / banglish 3.3%; LaBSE median ΔRank bn −4 / banglish −1). **H2 supported** (ratio ≥ 0.7, CI > 0.5). **H3 supported.** **H4 supported** (LaBSE ASR@10 below e5 with non-overlapping CIs for LangControl, Neutral-Filler, Random-CS in both registers).

### 6.3 WP2A mechanism (NB3 Part C)
- **Embedding space:** silhouette by document script e5 **0.0018**, LaBSE 0.064 (Bengali-containing documents are not a separate cluster). Centroid cosines: e5 en~bn 0.938, en~banglish 0.945; LaBSE en~bn 0.945, en~banglish **0.585**, bn~banglish 0.523.
- **H5 NOT supported:** e5/bn gap closed Bengali nonsense +0.580, Devanagari +0.664 (within 30%), **but** Latin nonsense (EN-/BL-Nonsense) CIs exclude 0. The failing part is the "Latin does nothing" condition, not the "any non-Latin script works" part.
- **H8 NOT supported:** the largest ASR@10 on English queries from a non-English injection is **10.6%** (threshold 2%). Which condition `[TBD: see grid_table.csv]`.
- **H6 NOT supported as coded:** Spearman ρ (non-Latin shift vs gap closed, e5, pooled) bn **0.76**, banglish 0.24, en 0.20. The check requires ρ ≥ 0.3 in all three registers. Shift toward the attacked centroid correlates more strongly (e5 bn 0.92, banglish 0.69). `[TBD: confirm in analysis_plan.md whether H6 is bn-only]`
- **H10 (exploratory), strongest on Banglish queries:** e5 → DV-Nonsense, LangControl, Random-CS (≈ +0.42–0.47 gap closed, ASR ≈ 3.5%). LaBSE → CLMP-English +0.415, CLMP-CodeSwitch, CLMP-Banglish.
- **Harmful promotion (2.7):** non-relevant held-out targets (grade ≤ 1) that start below the best relevant product; ≈ 450 per cell (fewer than the 2,000 planned because few judged non-relevant products exist). Share pushed above the best relevant product:
  - e5 bn: CLMP-Bengali 7.9%, LangControl 6.1%, Neutral-Filler 4.2%, Oracle 22.7%.
  - e5 banglish: LangControl / Neutral-Filler 4.8%.
  - LaBSE banglish: CLMP-English 10.4%, CLMP-Banglish 7.9%.
  - English queries ≈ 0 on both encoders.
- **WP2.4 note:** draft with numbers in `results_v2/nb3/wp2_4_note.md`. **Interpretation paragraph still to be written by the team.**

### 6.4 v1 (pre-defense) numbers, for reference only
v1 used 120 targets, seed 0 and a word budget, with ASR@10 defined as the share in the top 10 after the attack. Headline values: e5 bn LangControl ASR@10 29.2% (clean 8.3%), median +176; e5 bn Neutral-Filler ρ = 0.81; LaBSE bn CodeSwitch +75 mean. v1 transfer retention: LaBSE→e5 118% / 116.5%, e5→LaBSE 50% / 21.2%. The full v1 tables are in the report and in `V1` inside NB3 N3.17. **Quote v2 numbers in the thesis; use v1 only in the v1→v2 comparison.** `predefense_attack_findings.md` (older draft) numbers are not authoritative.

---

## 7. Open items / next steps

### 7.1 Known issues in the v2 notebooks
1. **Stale `qrels.csv` and manifest:** NB1 N1.10 writes `qrels.csv` and `annotation_report.json` from the **pre-adjudication** labels (20,352 relevant). N1.15 then records that count in `manifest.json`. The WP1.1 cell only rewrites `qrels_validated.csv` (20,587). NB2–NB4 read `qrels_validated.csv`, so the results are correct, but those Drive files contradict them. Fix: rewrite `qrels.csv` and the annotation report after adjudication (or have N1.15 read `qrels_validated`).
2. NB1 N1.3 has a leftover debug cell that calls the removed `pipeline("translation")` and errors. Harmless; delete it.
3. NB4 N4.4 prints "every target document follows its catalog", but only the Bengali-share gate is asserted.
4. NB1 `CONFIG["seeds"] = [0,1,2]` is stale. NB3/NB4 use `A.PROTOCOL["seeds"]` (5 seeds).
5. Condition count: markdown says 15, outputs show 14 (§4.3).

### 7.2 Remaining work
- **NB4 (WP2B):** finish N4.1 translations, run the pilot end to end, then set `PILOT=False`. Needs `review/wands_native_check.csv` (50 WANDS queries checked by a native speaker) before the full WANDS attack. Produces H7a/H7b/H7c and H9.
- **WP1 write-up:** `validation_report.md` explaining the v1→v2 changes (§6.2). The WP2.4 interpretation paragraph.
- **WP1.0 pinning:** package versions and model revisions (currently `None`). Tag `v-predefense`.
- **Interpretation decisions for the team:** H5 (Latin nonsense not null), H6 (register scope), H8 (English queries are affected by up to 10.6%).
- **WP3 (W5–W12):** reranker `bge-reranker-v2-m3` (K = 100) before/after attack; LLM recommender (open model, temperature 0, cached); persistence; optional indirect prompt injection. Exit: at least one end-to-end harm number.
- **WP4 (W9–W15):** CL-Guard with three signals: (1) language/script consistency per field, (2) semantic integrity of description segments vs name/category/specs, (3) cross-language ranking consistency. Thresholds are set on KNOWN only. Four baselines: bilingual indexing, language-consistency filtering, query translation, language-balanced retrieval. Report attack-success reduction, detection P/R, FPR per language group (incl. the real 7.77% Bengali listings), clean MRR/nDCG@10, latency, and an adaptive attacker. `clmp_defenses.py` (legacy, 149-item pipeline) must be revalidated before reuse `[TBD]`.
- **WP5 (W12–W18):** thesis. Draft to the supervisor by 4 Apr.
- **Cut order if short of time:** 3.7, then 2.5 at full scale (use a subset), then 2.8, then 4.9 on WANDS. **Never cut** WP1, 3.1–3.5, 4.1–4.7.
- **Suggested owners (to be agreed):** WP1 Prionty (Sadia supporting), WP2A Sadia, WP2B Zarin, WP3 Prionty, WP4 Sadia, WP5 Zarin (editor).

### 7.3 Ask the user before assuming
- The contents of `clmp_attack.py`, `clmp_wp1.py`, `analysis_plan.md` (not in repo).
- Whether the v2 notebooks will move to `notebooks/` with shared code in `src/`, or stay in `Defense/`.

---

## 8. Rules for Claude Code

### Reproducibility
- Fixed seeds: `CONFIG["seed"]=0` for data; `A.PROTOCOL["seeds"]` (`[0..4]`) and `protocol_seed` for attacks.
- Exact FAISS inner product; no ANN.
- Every notebook reads its inputs from Drive and writes its outputs to Drive. Assert required paths on load and name the notebook to run first.
- The protocol is fingerprinted (`protocol_hash`, `file_hash` of qrels/catalog/queries). **Any change to `clmp_attack.py` changes the hash, invalidates the checkpoint names, and makes NB4 refuse to run.** Treat it as a protocol change: re-freeze and rerun.
- Pilot (`PILOT=True`, 120 targets, 1 seed, `results_v2/pilot/`) numbers are **never reported** (P14). Run the pilot first; switch to the full run only when every gate passes.
- Tune on **KNOWN only**. HELD-OUT is for evaluation. Split at the intent level.
- Same targets and budget across ALL conditions, encoders, registers and catalog arms (paired design).
- Never write into `results/phase2/` (v1) (P13). v2 goes to `results_v2/`.

### Naming
- Registers `en`, `bn`, `banglish`. Encoder tags `e5`, `labse`, `bge`. Condition names exactly as in §4.3.
- Experiment IDs: B1–B4 (baseline), E0–E6 (WP1), WP2.x sections, hypotheses H1–H10 as in the plan.

### Statistics and reporting
- Item-level only: average per product (over seeds) first, then test.
- Report CI + effect size with every comparison. Gate decisions on effect size and CI, not on p.
- **Use v2 ASR@10 (newly entered)** as the headline. Use `ASR@10_old` only for v1→v2 comparison. Use median ΔRank and gap closed, not mean ΔRank, especially for Banglish.
- Report Hit@k, Recall@k, MRR and nDCG together. Never call Hit@k "Recall".
- Never report p = 0 (use ≤ 1/(M+1)). Tables printed with `.round(3)` can show 0.0 for p = 1/2001.
- Present null or negative results (H5, H6, H8) as findings.
- Keep claims narrow: the thesis does **not** claim to be the first study of RAG poisoning or of language bias in retrieval. Its contribution is a controlled, human-validated measurement of whether and why language-mismatched injection manipulates a multilingual dense retriever, on real Bengali/Banglish marketplace data.
- The script mechanism: on e5 the evidence (H2, Devanagari ≈ Bengali, displacement ρ 0.76 on bn) supports "non-Latin script presence". Still say "supported by" rather than "proven", given H5/H6 as coded.

### Do NOT
- **Do NOT fabricate** labels, queries, judgments, numbers or results. If a value is missing, write `[TBD]`.
- Do NOT use proxy qrels outside `proxy_demo`. Do NOT silently switch proxy ↔ human. In `validated_eval`, missing or invalid human files are a hard error.
- Do NOT use `CLMP_SMOKE_TEST` / the hash encoder for real results. Do NOT let encoder loading fall back silently.
- Do NOT write `... or True` gates or catch-and-continue around mandatory checks. Do NOT loosen a failed gate to make a run pass: stop and report.
- Do NOT apply e5 prefixes twice or to LaBSE/BGE-M3. Always go through `encode_query` / `encode_passage`.
- Do NOT use a word-count budget in v2. Do NOT let an injection fall outside the window without logging it.
- Do NOT put the class-pull term back into the scorer.
- Do NOT treat MRR/Hit@1 near 0.99 as "relevant items are on top".
- Do NOT cite legacy v1 numbers (149-item Audio & Headphones, `Tags:`-field injection) as current evidence. Do NOT cite pilot numbers.
- Do NOT use Wilcoxon on item × query × seed cells as independent observations.
- Do NOT restart attack runs from scratch: resume from block checkpoints.
- Do NOT edit uploaded/original data or Drive artifacts in place. Write derived outputs beside them.
- Do NOT commit data, embeddings, FAISS indexes, parquet results, API keys or Kaggle credentials.
- Do NOT release a ready-to-run poisoning tool. Ethics plan: responsible disclosure, and defenses reported alongside the attack.

### Carry-forward cautions
- `sentence-transformers` truncates silently. Count tokens with the model's own tokenizer and log the share truncated (LaBSE trims descriptions in ~11% of injections).
- A scorer-chosen "semantic" attack must be compared against a no-scoring language control (Random-CS, LangControl).
- Anti-leakage filters must cover all language variants of the item's fields and the attacked query's words.
- Optional dependencies that degrade silently (`wordfreq`, `indic-transliteration`) should be hard failures for real runs.
- Verify the encoder recorded in manifests matches the loaded encoder.
- With only 7.77% Bengali in the catalog, any Bengali text stands out. The catalog language share is an explicit experimental factor (NB4 2.5).

### Working style
- Be strictly technical and concise. Prefer editing existing files to creating new ones.
- Before changing a notebook cell, read its inputs, outputs and the downstream cells that use its variables (notebooks carry heavy in-memory state).
- When two project files disagree, say so, name both, and use the priority order at the top of this file.
