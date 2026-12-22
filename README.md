# DuckCrab + Neon on BIRD Mini-Dev (2026-10-28 Revised, 3 Dialects)

Technical report and full 1,500-query SQL prediction archive for **DuckCrab + Neon** on the **2026-10-28 revised BIRD Mini-Dev (`Mini-Dev 1024`)** benchmark across **SQLite**, **MySQL**, and **PostgreSQL**.

- **Author / Affiliation**: `tteggu87`, Independent
- **Evaluation Date**: December 21–23, 2026
- **Protocol**: Strict Zero Gold Leakage during all SQL generation, agentic tool loops, execution-grounded witness verification, and multi-dialect checks.

## 1. Headline Results (Strict Official Execution Accuracy `set == set`)

| Engine | Strict EX (%) | Matches | Pred SQL Errors | Gold SQL Errors |
|---|---:|---:|---:|---:|
| **SQLite** | **95.40%** | 477 / 500 | 0 | 0 |
| **MySQL** | **95.00%** | 475 / 500 | 0 | 1 |
| **PostgreSQL** | **95.80%** | 479 / 500 | 0 | 0 |
| **3-Dialect Overall** | **95.40%** | **1,431 / 1,500** | **0** | **1** |

- **SQLite note**: Evaluated on the same 30-second-timeout strict `set == set` harness (`477/500 = 95.40%`; normalized set EX `479/500 = 95.80%`; `0` errors, `0` timeouts).
- **MySQL note**: Evaluated against live local **MySQL 26.10.0** (`75/75` tables loaded from official `MINIDEV_mysql/BIRD_dev.sql`, 30s timeout). `0` prediction errors; `1` reference gold query errored/timed out and received `0` credit. Normalized set EX is `96.60%` (`483/500`).
- **PostgreSQL note**: Evaluated against live local **PostgreSQL 16.14** (`75/75` tables loaded from official `MINIDEV_postgresql/BIRD_dev.sql`, 30s timeout). `0` prediction errors, `0` gold errors. Normalized set EX is `96.40%` (`482/500`).

## 2. Paired Ablation: `Neon` Standalone vs. `DuckCrab + Neon` (SQLite Full 500)

To isolate the semantic-layer and MCP ergonomics contribution of **DuckCrab** from the base model (**Neon**), we ran an apples-to-apples fixed-prompt baseline of **Neon standalone** (zero DuckCrab tools, zero SQLite execution/probing, strict zero gold leakage) on the exact same 2026-10-28 SQLite split and 30-second evaluator:

| Configuration | Strict Official EX (`set == set`) | Normalized Set EX | Paired 2×2 (Both Pass / DC Fixed / DC Regressed / Both Miss) | Exact McNemar `p` |
|---|---:|---:|---|---:|
| `Neon` Standalone (Fixed-Prompt) | 90.00% (450/500) | 90.40% (452/500) | — | — |
| **`DuckCrab + Neon`** | **94.60% (473/500)** | **95.00% (475/500)** | `443 / +30 / -7 / 20` | **`0.000191`** |
| **Net Lift** | **+4.60%p (+23 Q)** | **+4.60%p (+23 Q)** | — | Statistically significant |

## 3. Per-Database Breakdown (Full 500, Strict EX)

| Database (`db_id`) | Questions (`n`) | SQLite | MySQL | PostgreSQL |
|---|---:|---:|---:|---:|
| `california_schools` | 49 | 41 / 49 (83.67%) | 44 / 49 (89.80%) | 45 / 49 (91.84%) |
| `card_games` | 69 | 67 / 69 (97.10%) | 67 / 69 (97.10%) | 67 / 69 (97.10%) |
| `codebase_community` | 31 | 29 / 31 (93.55%) | 29 / 31 (93.55%) | 29 / 31 (93.55%) |
| `debit_card_specializing` | 14 | 14 / 14 (100.00%) | 14 / 14 (100.00%) | 13 / 14 (92.86%) |
| `european_football_2` | 31 | 31 / 31 (100.00%) | 30 / 31 (96.77%) | 30 / 31 (96.77%) |
| `financial` | 46 | 45 / 46 (97.83%) | 44 / 46 (95.65%) | 43 / 46 (93.48%) |
| `formula_1` | 55 | 53 / 55 (96.36%) | 52 / 55 (94.55%) | 54 / 55 (98.18%) |
| `student_club` | 37 | 34 / 37 (91.89%) | 33 / 37 (89.19%) | 34 / 37 (91.89%) |
| `superhero` | 50 | 50 / 50 (100.00%) | 50 / 50 (100.00%) | 50 / 50 (100.00%) |
| `thrombosis_prediction` | 86 | 84 / 86 (97.67%) | 83 / 86 (96.51%) | 84 / 86 (97.67%) |
| `toxicology` | 32 | 29 / 32 (90.62%) | 29 / 32 (90.62%) | 30 / 32 (93.75%) |
| **Total** | **500** | **477 / 500 (95.40%)** | **475 / 500 (95.00%)** | **479 / 500 (95.80%)** |

## 4. Method Overview

**DuckCrab** is a domain-agnostic semantic ontology and MCP (Model Context Protocol) runtime for structured and unstructured data (proprietary source code is not included in this public benchmark archive).

1. **Deterministic Tabular `DataTrap` Profiling**: At pack-build time (without viewing benchmark questions or gold SQL), DuckCrab deterministically profiles every column and emits compact `DataTrap` warnings for four common relational data hazards:
   - `leading_zero_text_key` (e.g., fixed-width text IDs that lose leading zeros on implicit integer cast)
   - `numeric_stored_as_text` (numeric values stored in `TEXT`/`VARCHAR` columns)
   - `multi_value_delimiters` (comma/semicolon-delimited fields requiring splitting, excluding ISO/slash dates, URLs, thousands-formatted numbers, HTML, and long prose)
   - `high_null_rate` (`null_rate >= 0.85`, preventing joins or filters on sparse denormalized columns when canonical foreign-key tables exist)
2. **MCP Ergonomics for Agentic Exploration**:
   - Direction-preserving one-line join path summaries (`A -[REL]-> B`) and edge-relation filtering in ontology path queries.
   - Cross-row aggregate character budgets for bulk evidence lookups, surfacing relevant `DataTrap` warnings on the first turn while cutting read-only SQLite probes by **35.7%** on our stratified pilot slice.
3. **Cross-Dialect Execution & Verification**:
   - SQLite predictions are generated by **Neon** using DuckCrab MCP tools and read-only execution checks, then transpiled to MySQL and PostgreSQL via universal AST transpilation grounded in live `information_schema.columns` introspection (preserving exact identifier casing, dialect-specific date/time/regex/type-cast semantics, and read-only 3-way execution verification).
   - No benchmark-specific or database-specific hardcoded rules were added to DuckCrab core, and no reference gold SQL was ever inspected or included in any prompt.

## 5. Verification Artifacts & SHA-256 Checksums

All 1,500 predicted SQL queries are included in this repository for independent verification:

| File | Records | SHA-256 |
|---|---:|---|
| `predictions_sqlite.jsonl` | 500 | `958629d7b504110c1e8e8dbee8bfe5914f0ad4d89a2311392145bc4bcfae7992` |
| `predictions_mysql.jsonl` | 500 | `562e0272aeced8ee6cad3179535fec8cff7ea50bda07190880114ea32a2d2a6d` |
| `predictions_postgresql.jsonl` | 500 | `f6fce48f6e6259f26694c1379f146bd643517caee4b71824ee05f040021009b2` |
| `manifest.json` | metadata | see file |

Official 2026-10-28 dataset checksums verified during evaluation:
- `mini_dev_mysql.jsonl`: `4012f6afbcbe12733e64ac563192ff80d87a2664d55f41fe55a3bc71e15cfdc6`
- `mini_dev_postgresql.jsonl`: `ff8b561724d8e643bc906434e9e612cc43a782a385764f1c288ffe82c73cbc2c`

## 6. Contact

For questions or verification inquiries, please open an issue on this repository or reach out via GitHub (`@tteggu87`).
