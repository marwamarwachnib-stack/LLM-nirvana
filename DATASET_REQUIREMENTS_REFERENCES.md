# Dataset Requirements — collected from GitHub

Requirements actually used by 5 public datasets/benchmarks close to this project
(LLM vs Pynguin test generation, coverage on small Python programs).
Everything below was read from each repository's README, data files and config (Nov 2026).

---

## 1. TestEval — LLM test-case generation benchmark
Repo: https://github.com/LLM4SoftwareTesting/TestEval · License: MIT (`croissant.json`)

**Size**
| item | value |
|---|---|
| programs under test | 210 (LeetCode Python solutions) |
| target lines | 1340 |
| target branches | 983 |
| target paths | 854 |

**Record schema (`data/leetcode-py.jsonl`)**
| field | type | description |
|---|---|---|
| task_num | int | LeetCode problem id |
| task_title | string | problem title |
| difficulty | int | difficulty level (README says 0–2; data file contains values 1, 2, 3) |
| func_name | string | function name of the solution |
| description | string | problem statement |
| python_solution | string | the program under test |
| blocks | list | target branches |
| target_lines | list | target lines |
| python_solution_instrumented | string | instrumented code to record execution paths |
| sampled_paths / sampled_condition_paths | list | target paths |

**Environment:** Python >= 3.10, `pytest-cov>=5.0.0`, `sortedcontainers`, LLM SDKs (openai, google-generativeai, transformers).

**Generated-test format required:**
`{'task_num', 'difficulty', 'func_name', 'code', 'tests': [list of test cases]}`

**Metrics:** overall line/branch coverage, targeted line, targeted branch, targeted path coverage, test correctness.
**Metadata standard:** Croissant (`croissant.json`).

---

## 2. CodaMOSA — Pynguin + LLM (ICSE'23)
Repos: https://github.com/microsoft/codamosa (tool + replication) · https://github.com/microsoft/codamosa-dataset (results)
License: MIT (Pynguin 0.19.0 base parts LGPL-3.0)

**Benchmark selection**
- 486 Python modules from real open-source projects (`replication/scripts/modules_base_and_name.csv`, e.g. `PySnooper,pysnooper.tracer`).
- Benchmarks were **filtered using preliminary experiment results** (stored in `benchmarks-docker.tar.gz`).
- Each target project must provide a `package.txt` (requirements.txt format; `pipreqs` suggested) listing its dependencies.

**Run requirements**
- Python 3.10, Poetry, Docker (`linux/amd64`), bash.
- Pynguin options used: `--coverage_metrics BRANCH,LINE`, `--maximum_search_time 120`, `--assertion-generation NONE`, `--output_variables TargetModule,CoverageTimeline`.
- 7 configurations (`config-args/`): `mosa`, `codex-only`, `codamosa-0.8-uninterp` (main), and ablations (temperature 0.2, no uninterpreted statements, no targeting, small test context).
- Multiple runs per module (`BENCHMARK-i` = i-th run).

**Output files per run**
| file | content |
|---|---|
| `codex_generations.py` | raw LLM-generated tests |
| `codamosa_timeline.csv` | time (s) vs. cumulative accepted LLM tests |
| `statistics.csv` | all Pynguin statistics (coverage, etc.) |
| `test_MODULE.py` | final passing tests |
| `test_MODULE_failing.py` | final tests that throw exceptions |

**Integrity:** large files distributed with git-lfs + MD5 checksums.

---

## 3. ClassEval — class-level benchmark
Repo: https://github.com/FudanSELab/ClassEval · Data: `data/ClassEval_data.json`

**Size:** 100 classes, 410 methods, avg. 33.1 test cases per class — **manually crafted**.

**Diversity requirements**
- Topics: management systems, data formatting, math operations, game development, file handling, database operations, NLP.
- Method dependency types: *Library*, *Field*, *Method*, *Standalone*.

**Exclusion decisions (from `data/README.md`)**
- Excluded multi-class tasks with **inheritance / polymorphism** (models failed to compile, outputs too flexible to test).
- Tasks must be relatively independent and testable; descriptions precise (contract-programming style skeletons).

**Record schema:** `task_id, skeleton, test, solution_code, import_statement, class_name, class_description, class_constructor, fields, test_classes, methods_info[method_name, method_input, test_code, solution_code, dependencies]`

**Environment:** Python >= 3.8, pinned versions (`~=`) in `requirements.txt`.

---

## 4. HumanEval — hand-written evaluation set
Repo: https://github.com/openai/human-eval (deprecated, kept for reference)

- 164 hand-written problems, `data/HumanEval.jsonl.gz`.
- Schema: `task_id, prompt, entry_point, canonical_solution, test`.
- Sample format: `{"task_id", "completion"}` in JSON Lines.
- Requirements: Python >= 3.7; **execution must run in a security sandbox** (execution call commented out by default).
- Ships `example_problem.jsonl` / `example_samples.jsonl` as a sanity check (expected pass@1 = 0.5).

---

## 5. BugsInPy — real bugs database
Repo: https://github.com/soarsmu/BugsInPy

- 17 real projects, 501 bugs (counted in `projects/*/bugs/`).
- Per project `project.info`: `github_url, status, cause`.
- Per bug `bug.info`: `python_version, buggy_commit_id, fixed_commit_id, test_file` + `bug_patch.txt`, `run_test.sh`, **fully pinned** `requirements.txt` (`==`).
- Docker image for reproducibility; CLI: `info, checkout, compile, test, coverage, mutation, fuzz`.

---

## Common requirements (synthesis → apply to LLM-nirvana)

| # | Requirement | Seen in |
|---|---|---|
| R1 | Fixed, documented size + category breakdown | all |
| R2 | Source URL + license per item | TestEval, BugsInPy, CodaMOSA |
| R3 | One machine-readable record per task (JSON/JSONL) with a fixed schema | TestEval, ClassEval, HumanEval |
| R4 | Ground-truth code + entry point (`func_name` / `entry_point`) | TestEval, HumanEval, ClassEval |
| R5 | Explicit inclusion/exclusion criteria (e.g. no inheritance, filtered by pilot run) | ClassEval, CodaMOSA |
| R6 | Diversity across topics and dependency types | ClassEval |
| R7 | Pinned Python version and dependencies | BugsInPy, ClassEval, CodaMOSA |
| R8 | Fixed generated-test output format | TestEval, HumanEval |
| R9 | Line **and** branch coverage as metrics; record passing vs failing tests separately | TestEval, CodaMOSA |
| R10 | Same tool settings for every item (search time, seed/runs, temperature) | CodaMOSA |
| R11 | Multiple runs per item for randomness | CodaMOSA |
| R12 | Sandboxed execution of generated code | HumanEval |
| R13 | Reproducibility: Docker image / checksums / standard metadata (Croissant) | CodaMOSA, BugsInPy, TestEval |
