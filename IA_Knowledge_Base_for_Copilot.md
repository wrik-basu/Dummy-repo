# Impact Assessment (IA): Knowledge Base for the Code Base

**Owner:** RCAI&A, Impact Assessment · **Scope:** regulatory alert → RGL · RSM · ROB · Library Risk · Library Control · Control Instance · Policy · Procedure · **Data so far:** United States (161 in-scope alerts); UK, HK and Australia being set up · **Compiled:** 2 Dec 2026

> **How to use this file (for GitHub Copilot and new team members).**
> This is the design memory of the project: what each linkage level does, which data it reads (exact column names), the decision rules, the prompts and schemas, the outputs, the measured results, the approaches that were tried and rejected (and why), and the house coding rules.
> When code and this file disagree, **the code is the source of truth for behaviour** and this file is the source of truth for **intent**. Raise the difference; do not silently "fix" either.
> Items marked **[CONFIRM]** were not verifiable from the project documents and must be checked in the code.

---

## Table of contents

0. [Background and objectives](#0-background-and-objectives)
1. [Purpose and the hierarchy](#1-purpose-and-the-hierarchy)
2. [Glossary and ID conventions](#2-glossary-and-id-conventions)
3. [Environment, gateway and platform constraints](#3-environment-gateway-and-platform-constraints)
4. [Data sources and exact columns](#4-data-sources-and-exact-columns)
5. [Shared design rules (all levels)](#5-shared-design-rules-all-levels)
6. [Level A: Alert → RSM → RGL, and → ROB (RegMap)](#6-level-a-alert--rsm--rgl-and--rob-regmap)
7. [Level B: Alert → Library Risk → Library Control → Control Instance (Helios, Run B)](#7-level-b-alert--library-risk--library-control--control-instance-helios-run-b)
8. [Level C: Alert → Policy and Procedure (GPPS)](#8-level-c-alert--policy-and-procedure-gpps)
9. [Audit / quality-assurance method (separate from production)](#9-audit--quality-assurance-method-separate-from-production)
10. [The golden dataset problem (why recall against it is misleading)](#10-the-golden-dataset-problem)
11. [Approaches tried and rejected](#11-approaches-tried-and-rejected)
12. [Related workstreams that consume IA outputs](#12-related-workstreams-that-consume-ia-outputs)
13. [Scaling, deployment and other countries](#13-scaling-deployment-and-other-countries)
14. [House coding and prompt conventions](#14-house-coding-and-prompt-conventions)
15. [Known gotchas (bugs already hit)](#15-known-gotchas-bugs-already-hit)
16. [Open items](#16-open-items)
17. [Appendix: output files by level](#17-appendix-output-files-by-level)

---

## 0. Background and objectives

### 0.1 Background

- **Regulatory change management today.** The bank receives a continuous stream of regulatory developments (new rules, amendments, consultations, enforcement actions) through **RAPID2**. Each applicable alert must be assessed for impact: which regulations, obligations, risks, controls, policies and procedures it affects, and what must change. This is done largely **manually by SMEs and risk stewards**, searching across three separate systems.
- **Three disconnected systems of record.**
  - **RegMap** holds the regulatory library: regulations (RGL), regulation summaries (RSM) and obligations (ROB).
  - **Helios** holds the risk and control framework: library risks (LR), library controls (L1C) and operated control instances (1C).
  - **GPPS** holds the bank's policies and procedures.
  - There is **no reliable linkage between them** (RegMap's own mappings are broad, Helios and GPPS barely reference each other, GPPS records almost no policy ↔ procedure links). Creating these links, per alert and with evidence, is the core of this project.
- **Scale.** Across about 60 countries the bank expects ~6,000 alerts a month, of which ~4% (~250) are applicable and need an impact assessment. Manual assessment at this volume is slow, inconsistent between assessors and hard to evidence for audit.
- **Intake already exists upstream.** Before impact assessment, each alert goes through an applicability test (Yes / No), categorisation (RD, consultation, news, fines) and ML contextualisation (risk steward, theme, risk taxonomy L1–L3, line of business, legal entity). IA starts from an **in-scope, applicable** alert.
- **Reference data is weak.** The only existing "golden" mapping links alerts at **regulation level** and then explodes to every control / obligation under that regulation (~30× over-mapping at control level; 75% of obligation-level rows have no obligation ID). It cannot measure control- or obligation-level accuracy (section 10). This shaped the whole validation approach: independent LLM judge + planted traps + SME review.
- **Work so far.** The full chain has been built and audited on **US data (161 in-scope alerts)**; UK, Hong Kong and Australia are being set up with the same code. The policy / procedure level has been packaged for production deployment (IT asked for modular code; production has no IDE).

### 0.2 Objectives

**Business objective.** Build a scalable GenAI solution that, for each applicable regulatory alert, **automatically identifies which internal artefacts are genuinely impacted, explains each link with verbatim evidence, and highlights potential impact and gaps for SME validation**, so that regulatory impact assessment needs less manual effort while becoming more accurate, explainable, consistent and audit-ready.

**Specific objectives.**

| # | Objective | How it is met |
|---|---|---|
| 1 | Find the impacted **regulations, summaries and obligations** (RegMap) | Alert → RSM (embedding shortlist + LLM), RGL roll-up, ROB cascade (section 6) |
| 2 | Find the impacted **library risks, library controls and operated control instances** (Helios) | Run B: taxonomy + text-search candidates, LLM at each level (section 7) |
| 3 | Find the impacted **policies and procedures, down to section / sub-section** (GPPS) | Direct alert → document assessment, framework and jurisdiction rules (section 8) |
| 4 | **Explain every link** | Each link carries a decision, score, confidence, reasoning and verbatim quotes from both texts, checked by code |
| 5 | **Highlight gaps** | E.g. linked risk with no live control (framework gap), linked control with no linked instance (not operated), requirement with no home at a level (gap assessment, section 12) |
| 6 | **Prove quality without a golden dataset** | Independent LLM judge on samples, planted wrong links, rejection samples, SME packs (section 9) |
| 7 | **Build a trustworthy benchmark** | SME-validated, control- and obligation-level reference (100–200 pairs per level to start), then use it for prompt tuning and model upgrades |
| 8 | **Be production-ready and scalable** | One LLM call per pair, config-driven modular code, checkpoints, cost caps, error dictionary, logs; reusable for ~60 countries; vector DB for deployment (section 13) |
| 9 | **Feed downstream use** | Outputs in house schemas for the gap assessment, the regulatory compliance ontology / graph DB and the IA app (section 12) |

**Positioning.** The solution is an **AI-assisted discovery and impact-assessment tool**: it recommends links with evidence for SME / owner confirmation; it does not replace their decision. Links it finds outside the existing reference data are treated as **discoveries for review**, not errors.

**Success measures.** Judge-confirmed (and later SME-confirmed) precision by level and band; share of alerts reaching each level; possible misses from rejection samples; run-to-run consistency; cost and run time per alert; SME agreement once the benchmark exists.

---

## 1. Purpose and the hierarchy

When a new regulatory alert (a **RAPID2** record, category REGDEV) arrives and passes the applicability test, the IA pipeline finds what the alert impacts in three internal systems and explains each link with verbatim evidence, a score and reasoning, for SME / owner confirmation.

```
                              RegMap                                   Helios                               GPPS
Alert (RAPID2) ──► RSM (Regulation Summary) ──► RGL (Regulation)       Library Risk (LR)                    Policy
                    │  (RGL = roll-up of linked RSMs)                   │ mitigatedBy (RTCL mapping)         Procedure
                    └──► ROB (Obligation, child of RSM)                 Library Control (L1C)               (by GPPS section /
                                                                        │ instanceOf                          sub-section)
                                                                        Control Instance (1C)
```

| Level | System | Method in production | Status |
|---|---|---|---|
| Alert → RSM | RegMap | Top 50 active RSMs by embedding cosine similarity → LLM per pair | Built, audited |
| Alert → RGL | RegMap | Roll-up: RGL recommended if ≥ 1 of its RSMs is LINKED | Built, audited |
| Alert → ROB | RegMap | All active child obligations of each LINKED RSM → LLM per obligation | Built, audited |
| Alert → LR / L1C / 1C | Helios | **Run B**: taxonomy + L2 neighbours + text search candidates → LLM per pair, 3 levels | Built, audited, **adopted** |
| Alert → Policy / Procedure | GPPS | Direct: all policies; top 200 procedures by combined search → 1 LLM call per (alert, document) | Built (production package v1.1), audited |

Business goal: reduce manual regulatory impact-assessment effort with explainable, evidence-backed recommendations. **The main limitation found is the granularity / quality of reference ("golden") data, not model capability** (section 10). Next step: a control-level SME-validated benchmark.

---

## 2. Glossary and ID conventions

| Term | Meaning |
|---|---|
| **RAPID2 / alert** | Regulatory development record. Key `RECORD_ID`. Intake: applicability (Yes/No) → category (RD, consultation, news, fines) → ML contextualisation (risk steward, theme, risk taxonomy L1–L3, line of business, legal entity) |
| **RGL** | Regulation (RegMap). `RGL-…` / `Regulation ID` / `REG_ID` |
| **RSM** | Regulation Summary (RegMap), child of RGL. `RSM-…` / `Regulation Summary ID` / `SUM_ID` |
| **ROB** | Regulatory Obligation (RegMap), child of RSM. `ROB-…` / `Obligation ID` |
| **LR** | Library Risk (Helios record, `LR-…`, column `library_risk_id`) |
| **L1C** | Library Control (Helios, `L1C-…`, column `l1_library_control_id`) |
| **1C** | Control Instance (Helios, `1C-…`). **The ID is in column `name`**, not `resource_id` |
| **RTCL** | Helios risk-to-control mapping (LR ↔ L1C only) |
| **Risk taxonomy L1 > L2 > L3** | A classification scheme used as a tag on many things (alerts, LRs, RSMs/ROBs, GPPS procedures). **Not the same thing as a Library Risk.** LR is *classified as* a taxonomy node |
| **GPPS** | Global Policy & Procedure System. Policies `POL-<core id>`, procedures `PROC-<core id>` |
| **Steward tag** | The L1 > L2 > L3 risk-taxonomy tag assigned to the alert at intake |
| **Route** | How a Helios candidate was found: `structural` (Helios tag / mapping), `text` (text search), `both` |
| **Framework document** | A GPPS document setting out a bank-wide process every regulatory change passes through (e.g. *Response to Regulatory Change*); linked only if the alert requires that process itself to change |
| **Judge / reviewer** | Independent LLM prompt used for audit on a sample, never in the production path |
| **Silver reference** | Links implied by earlier work (e.g. alert → obligation → document). Unverified |
| **Clean reference** | Links found by the LLM and confirmed by the independent judge with quotes verified by code |

Graph / ontology node IDs (used by the ontology build): alerts `ALERT-<RECORD_ID>`; RegMap and Helios IDs as in source; `POL-<core id>`, `PROC-<core id>`; value nodes `TAX-L1|L2|L3-<name>`, `JUR-…`, `STEW-…`, `THEME-…`, `LOB-…`, `LE-…`, `REGULATOR-<code>`, `RA-<assessment id>`.

---

## 3. Environment, gateway and platform constraints

**Environment:** locked-down GCP / Vertex AI (europe-west2, CMEK, VPC-SC), cloud Jupyter notebooks that **restart nightly** (in-memory state is lost; everything must checkpoint to disk). **Production has no IDE**: code must run from the command line (`python -m …`).

**LLM gateway:** OpenAI-SDK-compatible HSBC AI gateway.
- Client: `openai.AsyncOpenAI(api_key="N/A", base_url=<BASE_URL>, http_client=httpx client with truststore SSL)`.
- Auth: `extra_headers={"Authorization": f"Bearer {token}"}` (migrated from the old `X-HSBC-E2E-Trust-Token` header). Token minted with `py_group_ai_tools` `GroupAIClient.get_dsp_token`; cache with short TTL and refresh / re-login on 401.
- **Never hard-code** base URL, staff ID, use case or quota project. Read them from environment variables (`IA_GATEWAY_BASE_URL`, `IA_STAFF_ID`, `IA_USE_CASE`, `GOOGLE_CLOUD_QUOTA_PROJECT`).
- Models usable for the use case (probe Nov 2026): chat `gpt-5.6-luna` (default), `gemini-3.5-flash`, `gpt-5.4-mini`, `gpt-5.4-nano`; embeddings **`gemini-embedding-001` only** (other embedding models return "no route"). The gateway publishes no model list: probe by name.
- Parameters by family: **gpt** family → `max_completion_tokens`; **gemini** family → `max_tokens`, `temperature`, `seed`, `reasoning_effort`. New models reject `logprobs` (so no logprob-based confidence; use rubric-based confidence).
- Measured throughput (19 Nov 2026 probe): concurrency **96** is the knee, ~800 calls/min, 0 errors. Longest US policy/procedure answer 2,505 tokens; `max_tokens: 8000` gives 3× headroom.
- Indicative prices used for cost estimates: input $0.20 / output $1.20 per million tokens (gpt-5.6-luna) **[CONFIRM current rates]**.

**Platform constraints:**
- Files exported off the work server: **≤ 100 KB each** (split Excel / parquet / text into parts; the team uses < 95 KB parts with a self-verifying merge).
- Internal GitHub **blocks zip / binary files** (pre-receive hook): push text only. HTML gets stripped in transfer, so send HTML as `.txt` and rename.
- BigQuery-exported parquet with `dbdate` columns crashes `pd.read_parquet` → always read with:
  ```python
  import pyarrow.parquet as pq
  df = pq.read_table(path).replace_schema_metadata(None).to_pandas(date_as_object=True)
  ```
- Python helpers are sometimes loaded with `exec(open("file.py").read())` in notebooks (cwd not on `sys.path`; `.txt` vs `.py`). The production package is a proper module (`python -m ia_pp`).

---

## 4. Data sources and exact columns

### 4.1 RAPID2 alerts
`../data/Rapid2_REGDEV_US_2020_2025.parquet` (2,391 alerts, 24 columns):
`RECORD_ID, ALERT_ID, INGEST_RULE_TYPE, RECORD_JURISDICTION_CODE, RECORD_JURISDICTION_NAME, RECORD_START_DATE, RECORD_END_DATE, ACTIVE_INDICATOR, RECORD_CATEGORY_CODE, RECORD_STATUS_CODE, RECORD_STATUS, REGULATOR_CODE, RISK_STEWARD_AREA_CODE, RISK_STEWARD_AREA_NAME, RECORD_THEME_CODES, RECORD_THEMES, LEVEL_1_RISK_TAXONOMY, LEVEL_2_RISK_TAXONOMY, LEVEL_3_RISK_TAXONOMY, TITLE, SUMM_CONTENT, SUMM_UPDATE, URL_TEXT, INTRO_TEXT`

- Alert text sent to the LLM = `TITLE` + `SUMM_CONTENT` + `SUMM_UPDATE` (+ `INTRO_TEXT` for policy/procedure) plus metadata (jurisdiction, regulator, own L1 > L2 > L3 tag). US median 803 chars, max 2,362. **Never truncated.**
- **No applicability, LOB or legal-entity columns in RAPID2** (intake values come from elsewhere; open item).
- Taxonomy fields can be pipe-joined; ~2% of alerts carry two L1 > L2 > L3 combinations.
- **In-scope alerts** = the `RECORD_ID`s in the alert → RSM output (`rsm_linkage_pairs_*.parquet`): 161 for the US.

### 4.2 RegMap: 7 extracts (`../data/Tactical_Regmap_Data/`, Excel)

| # | Rows (US) | Holds | Key columns |
|---|---|---|---|
| 1 | 2,706 | Regulator → Regulation → RSM | `Regulator Name, Regulator Code, Regulation Jurisdiction, Regulation ID, Regulation Title, Regulation Description, Regulation Status, Regulation Summary ID, Regulation Summary Status, …` |
| 2 | 3,398 | RSM text + taxonomy | `Regulation-ID, Regulation Summary ID, Regulation Summary Title, Regulation Summary Detail Text, Regulation Summary Status, Regulation Summary Risk Steward Area, Regulation Summary Risk Taxonomy l1 / L2 / L3` |
| 3 | 248,459 | RSM → LR → L1/L2 library control (human mapping) | `Regulation Summary ID, Regulation Summary Library Risk ID Number, Regulation Summary L1 Library Control ID Number, Regulation Summary L2 Library Control ID Number` |
| 4 | 39,989 | RSM → risk instance, applicable? | `Risk ID, Risk Instance Applicable?` |
| 5 | 251,830 | RSM → risk → L1 control instance, applicable? | `Risk ID, L1 Control ID, L1 Control Instance Applicable?, L2 Control ID` |
| 6 | 3,628 | Obligations | `Regulation ID, Regulation Summary ID, Obligation ID, Obligation Status, Obligation Title, Obligation Detailed Text, Obligation Citation, Obligation Expected Controls Description, Obligation Risk Taxonomy L1/L2/L3, Regulation Obligation Library Risk ID Number` (`-` means none) |
| 7 | 9,707 | Regulation assessments → obligation in scope, by business | `Regulation Assessment ID, Regulation Assessment Business, Regulation Assessment LoB Path, Obligation Evaluation Obligation ID, Obligation Evaluation In-Scope?` |

- Extracts 3–5 are RegMap's own human mappings: use them as **reference / candidate routes, never as truth** (they map ~200 controls per RSM).
- "Published" = active. Obligation universe for the US: 3,352 obligations (3,180 published).

Renames used in the older control-linkage engine: `Regulation Summary ID→SUM_ID`, `L1 Control ID→L1_CTRL`, `Regulation ID→REG_ID`.

### 4.3 Helios (`../data/Helios/`)

**Four tables:** risk, L1 control (holds instances + library-control fields), L2 control (**not used**), RTCL mapping.

- **`risk.parquet`** (US_Risk): 948 rows / **119 distinct `library_risk_id`** (several rows per risk; one node per risk). Key: `library_risk_id`, `title`, `library risk description`, `risk_status`, `risk_taxonomy_l1/l2/l3` (+ `_id`, `_short_name`), `risk_steward`, `risk_owner`, `business`, `legal_entity`, `risk_business_l1..l5`, `risk_legal_entity_l1..l5`, `applicable locations`.
- **Control file**: 3,763 rows, 85 columns; one row per control **instance** with its library-control fields. Key: **`name` = 1C ID** (e.g. `1C-00196042`), `resource_id` (numeric, *not* the 1C ID), `l1_control_title_alias` (instance title), `description`, `l1_library_control_id`, `l1_library_control_title`, `l1_library_control_description`, `l1_library_control_status`, `l1_control_status`, `business`, `l1_control_business_l1..l5`, `legal_entity`, `l1_control_legal_entity_l1..l5`, `control_owner`, `primary_risk_steward`, `control_type`, `control_effectiveness`, `design_effectiveness`, `covered_business`, `local_business_function`. Library controls = group by `l1_library_control_id`.
- **RTCL**: 4,834 rows. Key: `risk_library_id`, `l1_control_library_id` (may appear as `l1_control library_id`), `l2_control_library_id`, `risk_taxonomy_l1/l2/l3`, titles / descriptions / status. Table name in BQ: `aa_hsbc_helios_rtcl`.
- **Live status:** instances live = `Assessed` + `Pending Assessment` (and text not saying "demised"); retired / cancelled / draft excluded. US instance statuses: Retired 1,787, Assessed 1,673, Cancelled 241, Pending Assessment 57, Draft 5. Library controls: Published 330, blank 317, Retired 57.
- US live counts (Run B data check): live LR / L1C / 1C = 115 / 330 / 1,673; live LR↔L1C pairs 477; LRs with no live control 18; L1Cs with no live risk 20.
- Instances are **not** copies of their library control: 91% add ≥ 40% new words (local steps), so instances need their own decision.

Renames used in the older engine: `name→L1_CTRL`, `l1_library_control_id→L1_LIB_CTRL`, `l1_control_title_alias→ctrl_title`, `description→ctrl_description`.

### 4.4 GPPS (each file: `*_core_id, version_num, snapshot_time, transfer_date, json_data`)

- `us_policy_26_SEP.parquet` (local) + `global_policy_26_SEP.parquet` → **282–284 policies** after latest-published-version dedup.
- `global_procedure_26_SEP.parquet` → **1,127–1,180 procedures** (dedup on `procedure_core_id`, highest `version_num`; the version inside JSON is unreliable).
- Policy JSON: id `plcyCoreId`, `policyTitle`, sections `policyApplication.segment[]` (`sgmntTitlText`, `sgmntText`, **`sgmntDispInd`** (`N` = hidden in the GPPS UI → exclude), `sgmntReasonText`), `policyText` / `policyPurpose`, `policyRiskTypePrimary`, `versn.versNum` / `versStatCde` (`PUBL`), `segment[].objRel[]`, legal entity `legalEntyCde`.
- Procedure JSON: `procCoreId`, `procedureTitle`, sections `procedureApplication.segment[]` with **`proc`-prefixed** field names, `procedureRiskType`, `procedurePurpose`; no status field; mostly GLOBAL.
- **57% of policy segments are UI-hidden junk** (`sgmntDispInd = N`). Always use visible text only.
- Sections / sub-sections follow GPPS numbering (e.g. Section 3 > 3.2). US: 3,513 visible policy and 8,241 visible procedure sections / sub-sections.
- **~98% of documents have attachments** (PDF / Word) that are **not accessible** from the environment yet (GCS bucket needs a service account). Attachment-only impacts are out of scope.
- `objRel` targets: policy CNTRL → `cntlId`; policy REG → `objId` (= RegMap Regulation ID); policy PLCY → `objId`; procedure PLCY → **`objId`** (= policy core id; `cntlId` there is the policy MCR's control); procedure CNTRL → `cntlId`; procedure RISK → no ID, only `riskTxnmyL1Text / L2Text / L3Text`.
- GPPS records almost no policy ↔ procedure link that helps impact assessment (only 3 of 1,127 procedures reference a policy in the IA data check).

---

## 5. Shared design rules (all levels)

1. **One house prompt structure** for every LLM linking step: `ROLE` → `WHAT THE INPUT CONTAINS` → `CORE PRINCIPLES: ANTI-ANCHORING & HOLISTIC MAPPING` → `SEMANTIC BRIDGING` (equivalency rules regulator language ↔ internal language) → `TWO GUARDS AGAINST FALSE LINKS` → `INSTRUCTIONS` → scoring bands → examples → `FORMAT` (JSON only).
   - **Guard 1:** do not link against your own reasoning ("if you cannot name the concrete section/step the alert changes, it is NOT_LINKED").
   - **Guard 2:** a generic statement ("comply with applicable laws") or a different regime / entity / product is not a bridge.
   - Do **not** stack more "do not link" guards: v3 of the control prompt did that and rejected nearly everything.
2. **One response schema family** (names aligned across levels; parsers accept both old and new names):
   - `decision`: `LINKED` | `NOT_LINKED` | `INSUFFICIENT_EVIDENCE`
   - `link_score` (0–10) (older code: `relevance_score`)
   - `confidence_level` (1–5) (older code: `confidence_score`; independent of link score)
   - `evidence_from_alert` and `evidence_from_<target>` (verbatim substrings)
   - `reasoning` (two sentences: closest part of the target, then how the alert changes it or not)
   - level-specific extras (e.g. `linked_sections`, `impact_type`, `change_needed`, `coverage`).
   - Score bands in prompts: 8–10 the alert changes a specific requirement / step; 5–7 within the perimeter / objective; 1–4 tangential; 0 unrelated. Confidence: 5 explicit textual support in both texts; 3 clear conceptual link with gaps; 1 heavy assumptions.
3. **LINKED rule (Helios and GPPS; Phase-3 ontology work):** model says `LINKED` **and** `link_score ≥ 5` **and** both verbatim quotes are found in the source texts **by code**. A LINKED answer whose quotes fail is downgraded to `INSUFFICIENT_EVIDENCE` (Helios) / `NOT_IMPACTED` (GPPS). For RSM / ROB see section 6 **[CONFIRM threshold]**.
4. **Full text, never truncated.** Print proof (character counts sent vs source) before spending money. The policy/procedure package fails the run (`E-RUN-006`) if any document would be cut.
5. **Shortlisting is not linking.** Candidate generation (embeddings, taxonomy, mappings, TF-IDF) decides only what the LLM reads. Every link stands on the LLM's reading of the full text plus the code checks.
6. **Every link keeps provenance:** route / tier / candidate source, model, prompt version, run ID.
7. **Failed calls are not decisions:** record `ERROR` with an error code and retry on the next run; never count them as NOT_LINKED.
8. **Production = one LLM call per pair. No second (audit) call on every link in production** (management requirement). Audit runs separately on a sample (section 9).
9. Temperature 0 / fixed seed where the model accepts it; versioned prompts saved with each run.
10. Results are **recommendations for SME / owner confirmation**, not final decisions.

---

## 6. Level A: Alert → RSM → RGL, and → ROB (RegMap)

**Run / code name:** `RGL_Linkage_V4` (outputs `rsm_linkage_pairs_*`, `results_with_truth_*`, `rob_linkage_pairs_*`). Code folder in the work environment: `../Impact_assessment_WB/IA_RSM_RGL_AG_vF/…`.

### 6.1 Flow (agreed 1 Dec 2026)

```
Alert (in scope)
  └─ STEP 1  RSM shortlist: ACTIVE (published) RSMs only; top 50 per alert by
             embedding cosine similarity between the alert and the artefact text
             → LLM assesses each (alert, RSM) pair: decision, score 0–10, confidence,
               reasoning, supporting quotes
             → RSM LINKED?  NO → not carried forward
                            YES → feeds two PARALLEL branches:
       ├─ STEP 2  RGL roll-up (no LLM): parent RGL recommended if ≥ 1 of its RSMs is LINKED;
       │          explained by its strongest linked RSM
       └─ STEP 3  ROB cascade: ALL ACTIVE child obligations of each LINKED RSM;
                  LLM judges each obligation on its own (a linked RSM does NOT
                  automatically link its obligations) → obligation LINKED / NOT_LINKED
OUTPUT: recommended RGL, RSM, ROB links with score, confidence, reasoning, quotes
```

- The "self-audit" step (removing unverified evidence, lowering confidence) exists **for development only**; it is not part of the production flow.
- Embedding model for RSM / ROB similarity: **[CONFIRM]** (gateway offers only `gemini-embedding-001`).
- Whether RSM/ROB LINKED also requires `link_score ≥ 5` and verified quotes: **[CONFIRM in code]**. "Strongest linked summary" is assumed to be the highest score **[CONFIRM]**.

### 6.2 US numbers (verified in the ontology build, 29 Oct 2026)

| Level | Rows | LINKED | Other |
|---|---|---|---|
| Alert → RSM (`rsm_linkage_pairs`, column `final_decision`) | 8,297 | 1,334 | 6,910 NOT_LINKED, **53 ERROR** (re-run or exclude) |
| Alert → RGL (roll-up) | 4,961 alert × RGL pairs | 888 | |
| Alert → ROB (`rob_linkage_pairs`, carries parent `RSM_ID` / `REG_ID`) | 11,336 | 1,628 | 519 crashed calls (4.6%), 303 INSUFFICIENT_EVIDENCE |

Recall against the golden (Sep 2026 note): alert → RGL / RSM ≈ 92%; alert → ROB 89% raw / ~95% on the reachable set. UK run by the team: recall dropped to ~60% on 93 golden linkages (investigate).

### 6.3 ROB audit findings (independent judge, Oct 2026)

- Golden at obligation level is thin: 355,841 rows, 75% with **no obligation ID**; only **42 alert–obligation pairs (38 distinct obligations) for 26 of 161 alerts**.
- Recall on those 42: **78.6%** (33/42); 84.6% excluding bad reference data (retired obligation, obligation not in library, crashed call). The 3 golden links the model rejected: judge sided with the model all 3 times.
- Judge reliability: 30/30 planted wrong links caught; agreed with 50/50 model rejections; but agreed with only 16/33 golden links → a **strict** judge, so its confirmation rate is a floor.
- On the other 1,595 links: 359 confirmed, 45 needs SME, 1,191 disputed → precision **22–46%** after correcting for judge strictness.
- **Error pattern: 75% "right regulation, wrong obligation"** (model links many obligations of a correct regulation); 19% wrong jurisdiction / regulator / product; 4% vague theme; 3% weak evidence. Worst: RGL-00019486 (45 obligations across 69 alerts), RGL-00012351 (59 links, 0 confirmed).
- Evidence grounded: **84%** of model quotes found word for word.
- **992 published obligations were never considered** (2,188 of 3,352 in the model's universe; reason undocumented). 5 golden pairs were never assessed.
- Recommended fixes: keep only the obligations the alert actually changes (rank, keep top few); add a scope gate (jurisdiction / regulator / product, up to 223 bad links); re-run crashed calls; document the obligation-scope rule.

---

## 7. Level B: Alert → Library Risk → Library Control → Control Instance (Helios, Run B)

**Adopted method: Run B (taxonomy + LLM).** Output folder `output/helios_linkage_llm_RT_method2/`. Code folder in the work environment: `../Impact_assessment_WB/IA_Risk_Control_Revamped/…`.

### 7.1 Why Run B (vs Run A)

- **Run A** (taxonomy only, a business choice for auditability): alert → LR by the steward's L1 > L2 > L3 tag only; controls only from the RTCL mapping of the tagged LR; no text search.
- Run A's weakness: the LLM agreed with only **32–34%** of steward tags on content; only 84 alerts reached a library control and 60 an instance; recall unmeasurable (controls under any other risk never looked at). A wrong tag pushes its error down the chain.
- **Run B** keeps the tag but lets the LLM consider other plausible risks and judges every candidate on its own text.

### 7.2 Run B flow and settings

```
Alert ──► STEP 1 LR candidates ──► LLM per pair ──► 3 checks ──► LINKED LRs
                                                                   │
          STEP 2 L1C candidates ◄─────────────────────────────────┘ (+ steward-tagged LR)
                 ──► LLM per pair ──► 3 checks ──► LINKED L1Cs
                                                     │
          STEP 3 1C candidates ◄─────────────────────┘
                 ──► LLM per pair ──► 3 checks ──► LINKED 1Cs
3 checks = decision LINKED + link_score ≥ 5 + both quotes verbatim (else INSUFFICIENT_EVIDENCE)
```

| Setting | Run A | **Run B** | Why |
|---|---|---|---|
| Alert → risk | Taxonomy rule, no LLM | Tagged risk (full L1 > L2 > L3 path match) + **L2 neighbours** + text search; LLM judges every candidate | The tag is right ~1 time in 3 |
| L2 neighbours (`include_l2_siblings`) | off | **on**: every other live LR in the same L1 > L2, different L3 | Stewards usually have the right area (L1 > L2), not the specific L3 |
| Text-search risks per alert (`top_k_risks`) | – | **15** (TF-IDF) | At 5 the cut-off was too tight |
| Text-search controls per alert | 0 | **10** | Finds controls whose risk was missed |
| Text-search instances per alert | 0 | **20** | Same at instance level |
| Controls proposed from the steward-tagged LR even if the LLM rejected that LR | – | **yes** | Nothing Run A looked at is lost |
| Instance candidates | | **All live instances** (Assessed / Pending Assessment) of every LINKED L1C, no cap | |
| Decision rule | LINKED + score ≥ 5 + both quotes verbatim | same | |
| Text to LLM | Full, no truncation | same | |

Every link carries its **route**: `structural` (Helios tag / RTCL mapping from a linked or tagged risk), `text`, or `both`.

**How the risk settings were chosen (evidence):**
- Diagnostic run (top 5, no L2): 951 candidates, 160 LRs linked, tags confirmed 35%; LLM-linked risks spread flat across ranks 1–5 (cut-off too tight); of 103 rejected tags, 56 alerts got no risk at all.
- Final (top 15 + L2): linked non-tag risks present across ranks 1–14, dropping at 15 (diminishing returns, known limit). Of 104 rejected tags: **56 → a different L3 in the same L1 > L2**, 28 → a different L1 > L2, 20 → no risk.
- Tag matching: 161 full-path matches; 2 combinations unmatched ("retail credit risk regulatory reporting" has no Library Risk).

### 7.3 Run B results (US, 161 alerts)

| Level | Candidates judged | LINKED | Alerts with ≥ 1 link | Cost |
|---|---|---|---|---|
| LR | 3,730 (text 2,177 · L2 neighbours 1,392 · tag 161) | **370** (~2.3/alert; route: both 70, structural 130, text 170) | 140 | $3.02 |
| L1C | 3,084 (structural 1,474 · text 1,421 · both 189), from 476 alert–risk pairs | **1,105** (structural 756 · text 207 · both 142); link rate both 75%, structural 51%, text 15% | 148 | $2.62 |
| 1C | 23,102 (structural 19,882 · text 2,551 · both 669) | **2,650** (structural 2,068 · text 301 · both 281); 13 downgraded for non-verbatim quotes | 145 | $19.87 (2 h) |

Totals: 29,952 LLM calls, 0 failures, about $25.50. Steward tags confirmed by the LLM: **34%** (stable across 3 measurements).

**Audit (independent judge, every Run B link + 500 random rejections + 30 planted per level; 5,715 calls, $4.59):**

| Level | Links | Confirmed | Precision (95% CI) | Main dispute types |
|---|---|---|---|---|
| LR | 370 | 300 | **81%** (77–85) | wrong scope 56 |
| L1C | 1,105 | 765 | **69%** (66–72) | generic theme 176, wrong scope 125, unsupported 32 |
| 1C | 2,650 | 1,338 | **50%** (49–52) | wrong scope 745, generic theme 363, unsupported 160 |

- Judge reliability: planted wrong links caught 97% / 100% / 100%; agreed with rejections 99–100%; model quotes verbatim 100%.
- **Instance errors are made at instance level, not inherited:** 65% of disputed instances sit under a *confirmed* control (wrong business / product / jurisdiction of the instance). Fix = an **instance scope check** (instance business, product, jurisdiction must match the alert); removing wrong-scope links would lift instance precision to at most ~70%.
- Disputes concentrate in a few alerts (top 10 = 29% of disputes; e.g. 136996, 134368).

**Run A vs Run B:** alerts reaching an instance 60 → **145**; judge-confirmed controls 185 → **765**, instances 291 → **1,338**, at the same precision (control 66% vs 69%, instance 53% vs 50%); new links on pairs Run A never looked at: 570 control + 1,067 instance confirmed; run-to-run consistency on identical pairs 91% (control) / 97% (instance). RegMap check: **344 library controls and 712 instances** that only Run B found are confirmed by both the judge and RegMap.

**Gaps (Run B):**
- Linked LR with no linked L1C: 81 (58 framework gaps = LR has no live control; **35 of them are one risk, LR-00000849**).
- Linked L1C with no linked 1C: 524 of 1,105 (439 instances exist but none affected; 85 have no live instance).
- 282 linked controls found by text search whose mapped risks are not linked (unreachable by taxonomy route).
- 301 linked instances whose L1C is not linked (text search only: highest false-positive risk group).
- Deepest level per alert: risk + control + instance 135; risk + control 2; risk only 3; no linked risk 21 (about 11 of those still reach controls via tag / text).

**Recommended usage tiers:** HIGH = found by both routes, or risk chain at control level; MEDIUM = risk chain at instance level (after the scope check); REVIEW = text search only.

**Business note (Nov 2026):** the business says it cannot confirm / validate L1C and 1C links; an SME pack of 227 items exists (`helios_audit_B/helios_sme_review_pack.xlsx`).

### 7.4 Older Helios / control approach (history; superseded)

"Approach 1" (Sep 2026): alert → RGL/RSM (existing run) → RegMap RSM→control mapping → Helios text → LLM per alert × control. Standardised 4-file package: `control_linkage_engine.py` (`LinkageConfig`, `LinkageEngine`: `load_data`, `build_candidates` (RGL→RSM route, no embedding), `judge` (batched, parallel, checkpointed, resume), `score`, `save`, `cost`), `control_linkage_data_story.py`, `control_linkage_analysis.py` (`diagnose`, `recall_at_k`, `audit`, `review`, `waterfall`, `aggregate_to_l1c` (any child linked = max rule), `score_l1c`), `Control_Linkage_RUN.ipynb`. Control schema: `items[]` with `l1_control_id, decision, relevance_score (0–10), confidence_score (1–5), evidence_from_alert, evidence_from_control, reasoning` (`strict: True`). Its 102,217 candidates were measured against the over-mapped golden (section 10).

Prompt learning from that work: the winning prompt (v2.5 "holistic") read the **whole** control including the embedded library control / objective section; v3 failed by over-guarding. Across all prompt versions, audited model fault stayed ~1–3%: recall swings were precision/recall trades against the over-mapped golden, not capability changes.

---

## 8. Level C: Alert → Policy and Procedure (GPPS)

**Production package:** `ia_policy_procedure` v1.1 (module `ia_pp`), run ID pattern `IA-PP-{country}-PROD-V1`. Validated US notebooks: `IA_PP_NB1_production_run` (production) and `IA_PP_NB2_audit_and_storyboard` (audit + management storyboard).

### 8.1 Design decisions (with evidence)

| # | Decision | Evidence / reason |
|---|---|---|
| 1 | Link **directly** alert → document, **not via obligations** | Silver links (alert → obligation → document) checked against a clean 20-alert reference: only ~15% were real impacts and they held only ~40% of real impacts |
| 2 | Answer at **GPPS section / sub-section** level; GPPS JSON text only; hidden sections excluded; attachments out | Business asks for section-level answers; attachments inaccessible |
| 3 | Same house prompt structure and schema as other IA levels | Consistency; outputs combinable with RSM / ROB / control links |
| 4 | **Policies: read every policy in full for every alert** (no shortlist) | Best search still missed some policy impacts; full read costs little more (~$58 for US) |
| 5 | **Procedures: top 200 per alert by combined search ("method F")** | Top 200 held ~93% of procedure impacts in the benchmark; not extended beyond 200 |
| 6 | Embeddings: `gemini-embedding-001` | Only embedding model enabled |
| 7 | **One LLM call per (alert, document)**; no audit call in production | Management requirement |
| 8 | **Framework rule** for 5 framework / process documents | Without it they link to almost every alert (POL-42 was linked to 93% of US alerts) |
| 9 | **Jurisdiction rule** via document scope | A US alert can impact GLOBAL and US-LOCAL documents, never another country's local document (unless that country adopts the US rule) |
| 10 | Dropped: procedure discovery via parent policy | GPPS links only 3 of 1,127 procedures to a policy |
| 11 | Dropped: contents-page pre-screening of procedures | Kept only 52% of impacts alone (85% with search) |
| 12 | Prompt choice: **V1 prompts for business documents, V3 (framework) prompts for framework documents** | V3 on all documents was wrong; framework rule applies only to framework docs |

Search benchmark history (share of real impacts in top K, procedures, 20-alert clean reference): keyword top 50 → 11% (vs silver); embeddings top 50 → 53% / top 100 → 72%; with AI-written query plan: top 100 80%, top 150 90%, **top 200 94%** (later measured ~93%), top 300 97%. Policies with query plan: top 100 87%, top 150 97%, top 200 99%.

**Method F (procedure shortlist):** Reciprocal Rank Fusion (`rrf_k = 60`) of three rankings:
1. alert-text embedding cosine similarity to each procedure section;
2. **query-plan** embedding similarity: the LLM rewrites each alert **once** into several search queries (each requirement, affected business activities, how a policy / procedure would phrase it) (161 calls, ~$0.15);
3. TF-IDF keyword match (`ngram_max 2`, `min_df 2`, `max_df 0.5`).
The frozen shortlist is saved (`procedure_shortlist_top200.parquet`) and reusable (`run.reuse_search_from`).

### 8.2 Decision rules (agreed; identical for every country)

1. **LINKED:** model `LINKED` + `link_score ≥ 5` (`rules.link_threshold`) + **both verbatim quotes found** by code.
2. **Jurisdiction:** document scope ∈ {`GLOBAL`, `LOCAL_COUNTRY`, `LOCAL_OTHER`}. A link to `LOCAL_OTHER` → **`SCOPE_REVIEW`**, never IMPACTED.
3. **Framework documents** (`exceptions/framework_documents.csv`): impacted only if the alert itself requires that process to be updated, changed or rectified (`framework_change = YES`, framework prompt).
4. **Bands:** `IMPACTED` = score ≥ 8 (`rules.headline_min_score`); `POSSIBLE_IMPACT` = score 5–7 (SME queue); `NOT_IMPACTED` = everything else.

Framework documents (group-wide IDs, same for every country):

| doc_id | Title | Reason |
|---|---|---|
| POL-42 | Response to Regulatory Change | Every alert passes through it |
| PROC-1633 | Group-Wide Read-Across Procedure | Every alert passes through it |
| POL-79 | Change Execution Risk Policy | Governs change execution in general |
| POL-40 | Regulatory Compliance: Regulatory Reporting / Notifications | Governs regulatory reporting in general |
| POL-83 | Regulatory Reporting Risk Policy | Governs regulatory reporting in general |

The package flags new "hub" documents (model-linked to ≥ `rules.hub_alert_share` = 40% of alerts) as framework candidates for SME confirmation (`W-FWK-001`, `hub_candidates.csv`).

### 8.3 Prompt and schema (policy, business document)

Prompt inputs: `alert_text` (title, summary, update + metadata incl. the alert's own L1 > L2 > L3), `document_scope` (GLOBAL / LOCAL and which country), `document_text` (full visible text, each section labelled `[S<n> | <GPPS section number> <title> > <sub-section number> <title>]`). Only placeholder: `{{COUNTRY_NAME}}`. Semantic bridging examples: consumer protection ↔ fair treatment / disclosures / complaints; unclaimed property / escheatment ↔ dormant accounts; financial exploitation ↔ vulnerable customers; licensing / CE ↔ training / competence; records / retention ↔ records management; reporting-field rules (LEI) ↔ reporting data quality for that regime; AML / sanctions / KYC ↔ matching financial-crime sections.

Schema (`schemas/policy_business.schema.json`; procedure analogous with `procedure_id`, `evidence_from_procedure`):
```json
{ "required": ["decision"],
  "properties": {
    "policy_id": "string", "reasoning": "string",
    "decision": "LINKED | NOT_LINKED | INSUFFICIENT_EVIDENCE",
    "link_score": "integer 0-10", "confidence_level": "integer 1-5",
    "evidence_from_alert": "string|null (verbatim)", "evidence_from_policy": "string|null (verbatim)",
    "linked_sections": ["S4", "..."],
    "impact_type": "CHANGE_REQUIRED | REVIEW_REQUIRED | NONE",
    "change_needed": "string|null" },
  "x-evidence-field": "evidence_from_policy", "x-id-field": "policy_id" }
```
Framework schemas add `framework_change` (YES / NO). Lenient coercion: an invalid optional field → `W-LLM-001`, set to null; missing required field → retry (`E-LLM-003`). Cited S-ids not in the document → ignored (`W-LLM-002`).

### 8.4 Package structure (`ia_policy_procedure/`)

```
config/config.yaml            every execution parameter (model, concurrency, max tokens, seed, rules, paths)
prompts/                      query_plan.md, policy_business.md, policy_framework.md,
                              procedure_business.md, procedure_framework.md (one prompt per file)
schemas/                      one *.schema.json per prompt
exceptions/                   framework_documents.csv, skip_documents.csv (doc_id,title,reason); per country: exceptions/<CC>/
ia_pp/  cli, config, errors (error dictionary), logs, io_utils, gpps (GPPS JSON → sections), sources,
        scope (document scope + E-SCP-001 / W-SCP-002 guards), prompts, gateway (live / mock),
        shortlist (query plan, embeddings, RRF), runner (async worker pool, checkpoints, retries,
        circuit breaker, cost cap), rules (decision rules, bands), outputs, pipeline (stages),
        compare (run vs run), country (discover country settings)
tools/  make_fake_data, unpack_bundle, discover_country_settings, forget_pairs
tests/  test_offline.py, us_prompts_reference.json
docs/ERROR_CODES.md           generated: python -m ia_pp errors
README.md
```

Stages: `validate` ($0) → `prepare` ($0, cached) → `shortlist` (~$1) → `test_gate` (10 pairs: errors ≤ 1, quotes found ≥ 70%, projected cost ≤ cap) → `policies` (~$58 US) → `procedures` (~$51 US) → `results` ($0).

Key config (`config.yaml`): `model.chat_model: gpt-5.6-luna`, `max_tokens: 8000`, `temperature: 0.0`, `seed: 42`, `reasoning_effort: low` (gemini only); `execution.concurrency: 96`, `transport_retries: 4`, `answer_retries: 4`, `circuit_breaker_failures: 300`, `save_every: 400`; `search.proc_top_k: 200`, `rrf_k: 60`; `rules.link_threshold: 5`, `headline_min_score: 8`, `hub_alert_share: 0.4`, `published_only: true`; `run.max_cost_usd: 180`; `gateway.mode: live | mock`; country block `code, name, terms, codes, entity_codes` (US entity codes `HBUS, HCSU, HNAH, HTSU, AMUS`).

CLI: `python -m ia_pp check | run | status | explain <code> | errors | init-country --code UK --name "United Kingdom" | discover --config … [--apply] [--pairs …] | forget --docs POL-123,… | compare --run-a … --run-b … | check-gateway`. Run options: `--stage`, `--alert-ids-file`, `--alerts-limit`, `--output-dir`, `--mock`.

Exit codes: 0 ok · 1 some pairs without answer · 2 config / source / prompt problem (nothing spent) · 3 gateway problem · 4 cost cap · 5 test gate failed · 6 unexpected error · 130 interrupted (progress saved).

Guard rails: config / file / placeholder checks before any call; no-truncation check; cost gate before and live cost cap during (`spend_ledger.json`, across restarts); retries with back-off (harder on 429) and re-login on 401; wrong model / URL not retried (`E-GW-008`); circuit breaker (`E-GW-010`); tolerant JSON parsing + schema validation + retry; per-pair isolation of bugs (`E-RUN-004`); shortlist failure → procedures deferred, policies still run; append-only JSONL checkpoints (damaged last line skipped); thread-based asyncio runner so it also works inside Jupyter; verbatim-quote check.

Logging: one folder per run `<log_dir>/<run_id>/<YYYYmmdd_HHMMSS>/` with `run.log`, `errors.jsonl` (code, stage, alert, doc, detail), `llm_calls.jsonl` (ids, timing, tokens, status; no text), `payloads.jsonl` (only if `log_payloads: true`; contains document text), `config_used.yaml` (secrets masked), `run_summary.json`.

Error code families: `E-ENV`, `E-CFG`, `E-PRM`, `E-SCH`, `E-EXC`/`W-EXC`, `E-SRC`/`W-SRC`, `E-SCP`/`W-SCP`, `W-FWK`, `E-GW-001..012`, `E-LLM-001..004`/`W-LLM`, `E-EMB`/`W-EMB`, `E-SHL`/`W-SHL`, `E-RUN-001..006`, `W-CKP-001`. Full table in `docs/ERROR_CODES.md`.

### 8.5 Outputs (`../output/ia_policy_procedure_<CC>/production_run_v1/`)

| File | Content |
|---|---|
| **`ia_pp_alert_impacts.jsonl`** | Main output: one JSON per alert with IMPACTED / POSSIBLE_IMPACT / SCOPE_REVIEW documents, sections, evidence, change needed, score, confidence tier. Same layout as other IA linkages |
| **`ia_pp_pairs.parquet`** | Every (alert, document) read: house columns `RECORD_ID, DOC_ID, DOC_TYPE, …`, decision, `impact_status`, `link_score`, linked sections, quotes, reasoning, document scope, document role, `error_code` |
| `ia_pp_impacted_sections.parquet` | One row per impacted section / sub-section (GPPS number + title) |
| `ia_pp_results_summary.xlsx` | How to read, summary, per alert, by scope, framework documents, pairs without answer, document scope |
| `production/` | Exact prompts and schemas used + `production_config.json` |
| Working files | `units.parquet` (texts as sent), `alerts.parquet`, `document_scope.parquet`, `policy_ckpt.jsonl`, `procedure_ckpt.jsonl`, `query_plans.parquet`, `emb_*.npz`, `procedure_shortlist_top200.parquet`, `spend_ledger.json`, `hub_candidates.csv` |

Audit outputs (`audit/`): `storyboard_US.html` (management page), `storyboard_US.xlsx`, `audit_report.xlsx`, `sme_pack.xlsx` (blind, shuffled), **`sme_key.parquet` (never send to SMEs)**, `audit_pairs.parquet` (internal), `audit_ckpt.parquet`, `sme_scoring.xlsx` (after SMEs return the pack).

### 8.6 US production results (run IA-PP-US-PROD-V1, 19 Nov 2026)

| | Policies | Procedures |
|---|---|---|
| Documents read | 45,402 (all 282 × 161) | 32,200 (top 200 × 161) |
| IMPACTED (score ≥ 8) | 366 (2.3 / alert) | 1,421 (8.8 / alert) |
| POSSIBLE_IMPACT (5–7) | 789 (4.9 / alert) | 1,879 (11.7 / alert) |
| Judge confirms: IMPACTED band | 84% (CI 80–88) | 79% (CI 77–81) |
| Judge confirms: POSSIBLE band | 63% | 56% |
| Estimated confirmed links / alert | 5.0 | 13.5 |
| Alerts with ≥ 1 confirmed link | 144 / 161 | 159 / 161 |
| Random rejections confirmed correct | 99.6% (500) | 100% (500) |
| Planted wrong links caught | 100% | 100% |
| Framework documents linked | 0 | 0 |

Cost: production $110.02 + audit $9.23 ≈ $119. Time: production ~1.5 h at concurrency 96; audit ~10 min.

---

## 9. Audit / quality-assurance method (separate from production)

There is **no exhaustive golden dataset** for any level below RGL, so quality is estimated by an **independent LLM judge**, calibrated by traps, then confirmed by SMEs.

Standard audit design (used for RGL, ROB, Helios Run B, policy / procedure, ontology phases):
1. **Judge** = separate prompt and role ("assurance reviewer"); sees both full texts plus the model's output; returns `AGREE` / `DISAGREE` / `UNCERTAIN`, an **error type** (e.g. WRONG_SCOPE, FALSE_LINK_THEMATIC / generic theme, UNSUPPORTED, FALSE_LINK_CONTROL_ONLY) and its own verbatim quotes; judge quotes are also verified (failed → "needs SME").
2. **Sample:** every link (or a stratified sample by score band in production audits) + 300–500 random rejections (recall signal) + **30–50 planted wrong links** (tests leniency; target ≥ 90% caught).
3. **Metrics:** judge-confirmed precision with Wilson 95% CI, by band / route / level; possible misses from the rejection sample; disagreement types; per-alert concentration; consistency (re-run identical pairs).
4. **SME pack:** blind, shuffled, judge answers hidden (key kept separately); SME vs judge agreement measured on return.
5. **Caveats always stated:** judge and linker are the same model family (one model on the gateway), so they can share blind spots; judge confirmation is an estimate, not ground truth; the judge has been seen hallucinating justifications.

Rubric-based confidence (no logprobs): see the gap-assessment design (section 12): the AI returns categories and quotes; code derives scores from rule tables.

---

## 10. The golden dataset problem

- The business golden maps alerts at **regulation (RGL) level**, then explodes to every control / obligation under that regulation. Its RSM column is effectively blank (3 real values of 2,185 rows), yet those controls span **839 RSMs** in RegMap.
- Control level: 2,185 distinct controls → **64,303 exploded alert–control rows** (~30× over-mapping). Raw recall looked like 9%; an independent audit showed ~98% of "misses" were the model correctly rejecting over-mapped controls (model fault ~2%).
- Honest recall ladder (control linkage, Sep 2026): addressable 9.0% (5,294 / 58,770, misleading) → text-derivable 51.8% (5,294 / 10,222) → model-addressable 65.1% (5,294 / 8,129). The last two are audit-derived estimates.
- Obligation level: 75% of golden rows have no obligation ID; only 26 of 161 alerts have an obligation-level answer.
- **Precision against the golden is invalid**: the business confirmed the golden is non-exhaustive ("A→B doesn't mean not A→C"). Links outside the golden are **discoveries for SME review**, not errors.
- Framing: the golden is a specification gap (built for regulation-level tracking), not a mistake by anyone. The fix is a **control-level SME-validated benchmark** (100–200 confirmed pairs per level to start). SME packs: 200 RGL + 200 ROB items approved for manual review; Helios Run B pack 227 items; policy / procedure pack from NB2.

---

## 11. Approaches tried and rejected

| Approach | Level | Result | Verdict |
|---|---|---|---|
| Embedding top-K over all Helios controls | Control | Needed K = 3,000 for 95% coverage | Rejected (text similarity does not find domain-mapped controls) |
| Taxonomy (L1 risk) only for controls | Control | 82% coverage, 258k candidates; 18% of golden links cross taxonomies | Not better enough than the RGL route |
| Taxonomy + entity prefilter / + embedding rerank | Control | 82% / 71% at 1,200 | Rejected |
| Prompt v3 "over-guarded" | Control | Recall 2.4% | Rejected (too many DO-NOT-LINK guards) |
| Run A taxonomy-only | Helios | 60 alerts reach an instance | Replaced by Run B |
| Keyword-only / alert-only embeddings shortlist | GPPS | Too many misses | Replaced by method F (with query plan) |
| Alert → obligation → document (silver route) | GPPS | ~15% real, holds ~40% of impacts | Rejected; direct route adopted |
| Procedures via parent policy | GPPS | 3 of 1,127 procedures linked | Dropped |
| Contents-page pre-screen | GPPS | 52% alone, 85% with search | Dropped |
| Stricter procedure prompt v2 / v2.1 ("same activity / scope / step") | GPPS (ontology phase 3) | Removed 50–67% of confirmed links | Rejected at A/B gate |
| V3 framework prompt on all documents | GPPS | Wrong for business documents | V1 for business, V3 for framework docs |
| Second (audit) LLM call on every production link | All | Management requirement against it | Audit on samples only |

---

## 12. Related workstreams that consume IA outputs

**Gap assessment** (`GAP_ASSESSMENT_NOTEBOOK_v3`, cells 0–12): for each linked artefact (RSM, ROB, LR, L1C, 1C; RGL rolled up from RSM), does it already meet what the alert requires?
- Inputs: **linkage outputs only** (`rsm_linkage_pairs_*`, `rob_linkage_pairs_*`, Run B `links_risk/control/instance.parquet`), never the audit files; raw texts from RAPID2, RegMap ext 1/2/6, Helios.
- Steps: extract requirement points per alert (what, who, deadline, threshold, records, mandatory, new / changed, effective date) → compare element by element with each linked artefact with quotes → code decides coverage status, a level view ("no home" gap if no artefact at a level covers a requirement) and a tier T1–T4 → verify (quotes by code, judge with planted probes, T1/T2 re-run, 0–100 confidence from a fixed rubric) → JSON records conforming to published schemas, SME pack, management summary.
- **Design principle: the AI never outputs a number**; it returns categories, yes/no and quotes (evidence before label); code derives every status, tier, confidence and route from rule tables (`BASE_TIER`, `COVERAGE_TIER_SHIFT`, `CONF_RUBRIC`, `CONF_CAPS`, `CONF_BANDS`, `ROUTE`).
- Known weak spots (US): LR level gaps unsupported by the judge (0/22); urgency mostly UNKNOWN; ~25% of T1/T2 unstable on re-run (capped, routed to SMEs). Policy / procedure gaps not yet included.

**Regulatory compliance ontology / graph** (`claude/ontology_pipeline/`, notebooks 01–14): loads RegMap, Helios, GPPS, RAPID2 and all IA links into a property graph (US: ~15.6k nodes, ~685k edges). Layers: `FACT`, `INTAKE`, `AI_IMPACT` (alert impact, all decisions kept with judge verdict), `AI_STRUCTURE` (ROB → policy / procedure, ROB → control), `REFERENCE` (RegMap ext 3–5). AI links are reified as Link Assertions; **impact edges are materialised only from confirmed assertions**. Edge fields: `decision, score, confidence, evidence_from, evidence_to, reasoning, grounding, judge_verdict (AGREE / DISAGREE / UNCERTAIN / NOT_AUDITED), sme_status, route, tier, linked_sections, …`. Published as OWL / SHACL / SKOS (SHACL conforms on the US graph). Aligns to the Atlas ontology MVP (relationship types contains / supersedes / applies to / supports / contradicts / not applicable, mandatory link attributes).

**Obligation → policy / procedure (structure, not alert impact):** ROB → policy `policy_v2_verdicts.parquet` (127,210 rows, 17,056 LINKED, section view with `link_support`, `primary_section_no`); ROB → procedure `procedure_v2_verdicts.parquet` (use `run == "core"`: 10,663 LINKED). 8,486 ROB → policy links rest only on hidden text (tagged `HIDDEN TEXT ONLY`).

**Obligation → control (phase 3b):** 7 candidate routes; level 1 ROB → L1C 5,327 judge-confirmed (56%); level 2 ROB → live 1C 7,908 confirmed (57%). Control gap categories on published obligations: NO_CONTROL 52%, DESIGN_ONLY 2%, NOT_OPERATED 23%, PARTIAL_ONLY 7%, COVERED 16% (upper-bound estimates for SME validation).

Keep the two concepts separate: **ontology structure** (how artefacts relate regardless of alerts) vs **impact assessment** (what an alert touches).

---

## 13. Scaling, deployment and other countries

- Target: ~60 countries; ~6,000 alerts / month in total, of which ~4% (~250) are applicable and go through IA. Deployment runs **in batches**.
- **Vector DB** raised as a pilot dependency (embeddings of RSM / ROB first, policies / procedures later; technology choice left to IT), justified on cost and execution time at scale (library-level texts embedded once and reused; per-country alert linkage filtered by jurisdiction).
- Scaling principles: library-level linkage once globally; per-country alert linkage filtered by jurisdiction; mandatory scope check (business / product / legal entity / country) at instance and document level; multilingual GPPS; data residency, model-risk sign-off and SME capacity are dependencies.
- New country for policy / procedure (package section 12): `init-country` → fill `sources` (country RAPID2, alert-scope file, **local** policy file + the same global policy and procedure files) → `discover --apply` (derives `entity_codes` (legal-entity codes on ≥ 20% of local documents), `codes`, `terms` from the data) → `check --mock` (document scope; `E-SCP-001` if > 50% of local docs look like another country) → SME confirms framework candidates → pilot 20 alerts, policies only → hub check (`discover --pairs`) → full run. Decision rules never change per country.
- UK RGL / RSM / ROB run by the team: recall ~60% on 93 golden links (to investigate: country prompts, RSM universe, embedding coverage).

---

## 14. House coding and prompt conventions

- Notebooks: cell-by-cell, `# ====== CELL n: TITLE ======` headers with a lineage block (runs after / reads / writes / next), well commented, intuitive variable names, **all settings in CELL 1 / one config file**, explicit (hard-coded) paths preferred over glob magic in notebooks.
- **Inspect before you code:** never guess column names; print and check. Read-only diagnostic cells before any fix.
- **Never truncate LLM input**; print character-count proof before spending.
- Screen output short (~25–30 lines, photo-friendly); detail goes to Excel / parquet.
- Every LLM stage: cost estimate before the run, a small test gate (≈ 10 pairs), checkpoint / resume (append-only), live progress, cost cap.
- Prompts: house structure (section 5), JSON-only output, evidence fields before labels where possible, temperature 0.
- Production code: modular package, every parameter in YAML config, prompts and schemas in their own directories (one file each), exceptions in CSV, every failure carries an error code from the error dictionary, logs per run, mock gateway for offline simulation, no secrets in files (environment variables).
- Outputs keep **house column names** (`RECORD_ID`, `DOC_ID`, `DOC_TYPE`, `final_decision`, `link_score`, `evidence_from_alert`, `evidence_from_<target>`, `reasoning`) so downstream tools read every level the same way.
- Files to git: < 95 KB parts, text only, with a self-verifying merge (sha256 per file).
- Reporting language: plain English, every number calculated from outputs (nothing assumed), confidence intervals for precision, discoveries ≠ errors.

---

## 15. Known gotchas (bugs already hit)

| Gotcha | Fix |
|---|---|
| `dbdate` columns crash `pd.read_parquet` | `pq.read_table(p).replace_schema_metadata(None).to_pandas(date_as_object=True)` |
| Joined 1C on `resource_id` → 0% matches | 1C ID is in **`name`** |
| RegMap ROB → LR 0% | RegMap writes `-` for "none"; treat as null |
| Procedure → policy 0% | Policy ID is in `objRel.objId`, not `cntlId` |
| Helios judge verdicts not joined | Audit levels are named `risk / control / instance`, not `LR / L1C / 1C` |
| GPPS hidden segments counted as content | Filter `sgmntDispInd = N` |
| GPPS procedure version from JSON unreliable | Dedup on `procedure_core_id`, highest `version_num` |
| RSM count misreported (6,297) | Correct is 8,297 rows; ROB → procedure LINKED 10,663 (not 16,663) |
| Pandas 3: arithmetic on empty series failed | Use `sum()` / explicit defaults |
| Notebook kernel restarts nightly | Checkpoint everything; resume from disk |
| `python` not on PATH in Jupyter | Use `PY = sys.executable` and `!{PY} -m ia_pp …` |
| Old bundle parts unpacked (38 files instead of 41) | Check the version header (v1.1) on every part |
| Policy "misses" in audit were framework docs | Judge also gets the framework rule; stale reviews re-run via `judge_version` |
| Shortlist failure stopped the policy stage | Procedures deferred; policies continue |
| Schema / parser name drift (`relevance_score` vs `link_score`, `confidence_score` vs `confidence_level`) | Parsers accept both; new code writes `link_score` / `confidence_level` |

---

## 16. Open items

1. RSM / ROB: confirm whether the score threshold and quote check apply; define "strongest linked summary"; explain the 992 published obligations never considered; re-run the 53 RSM ERRORs and 519 ROB crashes; add obligation ranking / top-few and a scope gate.
2. Helios: build the **instance scope check** (business, product, jurisdiction); review outlier alerts (136996, 152311, 116262, 117481, 121567, 134368); investigate LR-00000849 and the 21 alerts with no linked risk; fold SME labels into a control-level benchmark.
3. Policy / procedure: SME review of the pack; attachments access (blocker); GPPS policy–procedure relationships not recorded (data finding); one row per impacted section and a "quote sits in cited section" check.
4. Intake: source for applicability / LOB / legal entity (not in RAPID2).
5. UK recall drop (~60%) on RGL / RSM / ROB.
6. Vector DB for deployment; batch orchestration for ~250 applicable alerts / month across ~60 countries.

---

## 17. Appendix: output files by level

| Level | Main linkage file | Audit |
|---|---|---|
| RGL | `results_with_truth_{model}_{comment}_{runid}.parquet` (alert × regulation: `final_decision`, `linked_rsm_ids`, scores, golden comparison) — RGL can also be rolled up from the RSM file | `output/rgl_output_audit/`: `audit_labelled_predictions.parquet`, `rgl_output_audit_results.xlsx`, `manual_review_pack.xlsx`, `manual_review_comparison.xlsx` |
| RSM | `rsm_linkage_pairs_{…}.parquet` / `.xlsx` (alert × summary: decision, score, evidence, reasoning) | Within the RGL audit |
| ROB | `rob_linkage_pairs_{…}.parquet` (alert × obligation, parent RSM / RGL), `rob_per_rsm_{…}.xlsx` | `output/rob_output_audit/`: `audit_labelled_predictions.parquet`, `rob_output_audit_results.xlsx`, `manual_review_pack.xlsx`, `not_judged_diagnosis.xlsx` |
| RGL / RSM / ROB extras | `review_table_{…}.xlsx`, `impact_rgl/rsm/rob_{stamp}.parquet`, `impact_report_{stamp}.xlsx`, `raw_response_log_{…}.parquet`, `kpis_{…}.parquet`, `fn_diagnosis_{…}.xlsx` | |
| LR / L1C / 1C (Run B) | `output/helios_linkage_llm_RT_method2/`: `links_risk.parquet`, `links_control.parquet`, `links_instance.parquet`, `helios_linkage_results.xlsx`, `helios_gaps_and_alert_summary.xlsx` | `output/helios_audit_B/`: `audit_labelled.parquet` (`level`, `RID`, `TARGET`, `audit_verdict`, `audit_verdict_final`; includes planted pairs), `helios_audit_results.xlsx`, `helios_sme_review_pack.xlsx`, `helios_disputes_by_parent.xlsx`; `output/helios_compare_A_vs_B/helios_run_A_vs_B.xlsx`; `output/helios_regmap_silver/helios_regmap_silver_check.xlsx` |
| LR / L1C / 1C (Run A, history) | `output/helios_linkage/` (same file names) | `output/helios_audit/` |
| Policy / Procedure | `../output/ia_policy_procedure_<CC>/production_run_v1/`: `ia_pp_alert_impacts.jsonl`, `ia_pp_pairs.parquet`, `ia_pp_impacted_sections.parquet`, `ia_pp_results_summary.xlsx`, `production/` | `.../audit/`: `audit_report.xlsx`, `storyboard_US.html`, `sme_pack.xlsx` (+ `sme_key.parquet`, never shared) |

Columns read by downstream code (gap assessment), first match wins:
- alert: `RECORD_ID`, `RID`
- decision: `final_decision`, `model_decision_label`, `decision`, `model_decision`
- score: `final_score`, `link_score`, `score`, `model_score`, `confidence_score`
- reasoning: `reasoning`, `rationale`, `model_reasoning`
- alert evidence: `evidence_from_alert`, `alert_evidence`, …
- target evidence: `evidence_from_target`, `evidence_from_regulation`, `evidence_from_rsm`, `evidence_from_rob`, `evidence_from_obligation`, `evidence_from_control`, `evidence_from_risk`, …
- IDs: RGL `RGL` / `REG_ID` / `Regulation ID`; RSM `RSM_ID` / `RSM`; ROB `ROB_ID` / `ROB`; LR `LR` / `TARGET` / `library_risk_id`; L1C `L1C` / `TARGET` / `l1_library_control_id`; 1C `1C` / `TARGET` / `name`.

---

*All judge-based figures are estimates for prioritising SME review, not validated results. Figures are US unless stated.*
