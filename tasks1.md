Awesome—here’s a crisply-scoped Augment-ready task plan to ship **`greenwash-bench`** (a CLI + GitHub Action that computes a *Greenwashing Score* for model-generated tests) **and** a companion blog post. Each task includes: objective, files to touch, acceptance criteria, and a suggested prompt you can paste into Augment.

---

# Phase 0 — Repo bootstrap (Python)

> Choice: Python for portability + mature tooling (pytest, coverage.py, mutmut).
> You’ll still be able to add a Node adapter later (StrykerJS) — see T-17.

### T-0.1 Create repo & project scaffold

**Objective:** Initialize a modern Python CLI repo with testing and packaging.

* **Files/Dirs:**

  ```
  greenwash-bench/
    pyproject.toml
    src/greenwash_bench/__init__.py
    src/greenwash_bench/cli.py
    src/greenwash_bench/core/*.py
    tests/
    README.md
    LICENSE
    .gitignore
  ```
* **Acceptance:** `pipx run greenwash-bench --help` (local path) prints usage via `python -m greenwash_bench`.
* **Augment prompt:**
  “Initialize a Python CLI package `greenwash-bench` using `pyproject.toml` (set `project.scripts` entry point `greenwash-bench=greenwash_bench.cli:main`). Add pytest config and minimal README. Create `cli.py` that prints help with `--help`.”

### T-0.2 Add tooling & dev workflow

**Objective:** Precommit, Ruff/Black, pytest, coverage.

* **Files:** `.pre-commit-config.yaml`, `ruff.toml`, `pyproject.toml` updates.
* **Acceptance:** `pre-commit run --all-files` passes; `pytest -q` runs zero tests successfully.
* **Prompt:**
  “Add pre-commit hooks (ruff, black, end-of-file-fixer), configure Ruff, enable `pytest` + `coverage`. Provide `make test`, `make lint`, `make format` targets.”

---

# Phase 1 — Core scoring engine

> Implement four signals + composite score (*Greenwashing Score*).

### T-1 Define Score schema & formula

**Objective:** Define dataclasses and math.

* **Files:** `src/greenwash_bench/core/scoring.py`
* **Content:**

  * `ScoreInputs`: `mutation_score: float`, `coverage_line: float`, `coverage_branch: float`, `assertion_density: float`, `mock_ratio: float`
  * `GreenwashScore` = `0.6 * mutation_score + 0.1 * assertion_density + 0.2 * mean(line, branch) - 0.1 * mock_ratio`
  * Clamp to \[0,1]
* **Acceptance:** Unit tests with edge cases (all zeros, all ones, mixed).
* **Prompt:**
  “Implement scoring dataclasses and functions per formula above, with pure, tested math and clamping.”

### T-2 Coverage extractor (pytest + coverage.py)

**Objective:** Run user’s tests and parse coverage (line & branch).

* **Files:** `src/greenwash_bench/core/coverage_runner.py`
* **Behavior:**

  * Run: `coverage run -m pytest -q`, then `coverage xml`
  * Parse `coverage.xml` → line %, branch %
* **Acceptance:** Fixture project (tiny sample) produces non-zero coverage; tests assert correct parsing.
* **Prompt:**
  “Implement `run_coverage(project_path)` that executes pytest with coverage, generates `coverage.xml`, parses line/branch coverage, returns floats. Include tests with a sample mini-project in `tests/fixtures/py/ok_project`.”

### T-3 Mutation testing adaptor (mutmut)

**Objective:** Compute **mutation score** using `mutmut`.

* **Files:** `src/greenwash_bench/core/mutation_runner.py`
* **Behavior:**

  * Run `mutmut run --paths-to-mutate src` (configurable target)
  * Then `mutmut results` parse: total, killed, survived → score
* **Acceptance:** On fixture repo with a deliberate bug, at least one mutant is *killed*. Tests simulate parsing output.
* **Prompt:**
  “Wrap `mutmut` to compute mutation score. Return `killed/total`. Add error handling if mutmut not installed. Provide unit tests that mock subprocess output to validate parsing.”

### T-4 Assertion density

**Objective:** Count assertions per test LOC.

* **Files:** `src/greenwash_bench/core/assertion_density.py`
* **Behavior:**

  * Parse test files under `tests/` recursively.
  * Count occurrences of `assert `, `self.assert*(` for `unittest`, and `pytest.raises`.
  * Density = `assertions / lines_of_test_code` (exclude blanks/comments).
* **Acceptance:** Fixture with known counts; unit tests assert exact density.
* **Prompt:**
  “Implement assertion density calculator for pytest/unittest. Include a tokenizer/regex approach and exclude comments/blank lines. Add tests with fixtures.”

### T-5 Mock dependency ratio

**Objective:** Detect over-mocking.

* **Files:** `src/greenwash_bench/core/mock_ratio.py`
* **Behavior:**

  * Detect imports/usage of `unittest.mock`, `pytest-mock`, `mocker`, and calls like `@patch`, `patch(`, `MagicMock(`.
  * Heuristic: `mock_only_tests / total_tests` where mock\_only\_tests have asserts only on calls (e.g., `assert mock.called` / `assert_called_once_with`) and no value assertions.
* **Acceptance:** Fixtures with 3 tests (2 mock-only, 1 real) → ratio = 0.66.
* **Prompt:**
  “Implement mock-only heuristic: a test is mock-only if all asserts target mock call metadata and there are no value/computation asserts. Provide deterministic tests with fixtures.”

---

# Phase 2 — CLI & UX

### T-6 CLI command surface

**Objective:** User-friendly CLI with JSON & Markdown output.

* **Files:** `src/greenwash_bench/cli.py`
* **Flags:**

  * `--project PATH` (default `.`)
  * `--src PATH` (for mutation target)
  * `--tests PATH` (default `tests`)
  * `--format json|md|both`
  * `--fail-under FLOAT` (exit non-zero if score < threshold)
  * `--timeout SECONDS`
* **Acceptance:** Running on fixtures prints a table + JSON; exit code respects `--fail-under`.
* **Prompt:**
  “Implement CLI orchestrator to run coverage, mutation, assertion density, mock ratio, compute composite score, and print report. Support JSON/Markdown/both and `--fail-under`.”

### T-7 JSON & Markdown reporters

**Objective:** Pretty output + badge URL.

* **Files:** `src/greenwash_bench/core/reporters.py`
* **Behavior:**

  * JSON schema: `{score, breakdown:{mutation, coverage_line, coverage_branch, assertion_density, mock_ratio}, timings, config}`
  * Markdown: summary table + interpretation bands (0–0.5 high risk, 0.5–0.8 mixed, 0.8–1.0 robust) + emoji.
  * Generate a **shields.io-style badge snippet** using score.
* **Acceptance:** Golden-file tests for MD; JSON validates against schema.
* **Prompt:**
  “Add JSON and Markdown reporters with deterministic formatting. Include a function `badge_markdown(score)` returning an embeddable badge URL with one decimal place.”

### T-8 Config file support

**Objective:** Optional `.greenwashbench.toml`

* **Files:** `src/greenwash_bench/core/config.py`
* **Fields:** targets, exclude patterns, timeouts, weights override (advanced).
* **Acceptance:** CLI picks config automatically; command-line flags override config.
* **Prompt:**
  “Implement TOML config loader with sensible defaults. Add precedence: CLI > config > defaults. Unit tests included.”

---

# Phase 3 — GitHub Action & CI

### T-9 GitHub Action

**Objective:** One-line CI integration.

* **Files:** `.github/workflows/greenwash.yml`, `action.yaml` or composite action folder `.github/actions/greenwash-bench/action.yaml`
* **Behavior:**

  * Steps: checkout, setup Python, install deps (including `mutmut`, `pytest`, `coverage`), run `greenwash-bench --format both --fail-under 0.75`
  * Upload Markdown report as artifact; comment summary on PR.
* **Acceptance:** Action runs green in this repo on PR; sample PR comment shows score and badge.
* **Prompt:**
  “Create a reusable GitHub Action and CI workflow that runs the tool, enforces `--fail-under`, and comments the score on PR using `actions/github-script`.”

### T-10 Sample project & e2e test

**Objective:** Prove it works end-to-end.

* **Files:** `examples/py_miniproject/` with a tiny lib and tests (some greenwashed).
* **Acceptance:** `greenwash-bench` run against example prints non-trivial metrics; an e2e pytest test asserts CLI exit code and parses JSON.
* **Prompt:**
  “Add `examples/py_miniproject` with intentionally weak tests. Add an e2e test invoking the CLI as a subprocess; assert JSON keys and threshold behavior.”

---

# Phase 4 — Robustness & DX

### T-11 Timeouts & graceful failure

**Objective:** Don’t hang CI.

* **Files:** `*_runner.py` modules and CLI
* **Behavior:** Subprocess calls honor `--timeout`; return partial results with warnings.
* **Acceptance:** Tests that simulate hanging subprocess and confirm fallback.
* **Prompt:**
  “Add timeout handling and structured warnings. If any signal fails, still compute a partial score (weights renormalized) and mark the missing metric in output.”

### T-12 Deterministic mode

**Objective:** CI stability.

* **Files:** Config + runners
* **Behavior:** `--deterministic` disables pytest randomization, fixes seed for flaky tests.
* **Acceptance:** Flag present and wired; docs updated.
* **Prompt:**
  “Add `--deterministic` flag to set env vars that stabilize pytest order and seeds. Document usage.”

### T-13 Weight overrides & profiles

**Objective:** Enterprise flexibility.

* **Files:** `config.py`, `scoring.py`
* **Behavior:** Support named profiles: `strict`, `balanced` (default), `lenient`, mapping to different weights / thresholds.
* **Acceptance:** Unit tests confirm profile loading and math.
* **Prompt:**
  “Implement profiles and weight overrides in TOML and CLI, with tests.”

---

# Phase 5 — Documentation & Packaging

### T-14 README with quickstart + badge

**Objective:** Developer-ready docs.

* **Files:** `README.md`
* **Sections:** Why greenwashing, install (`pipx install .` or PyPI later), quickstart, config, CI, interpreting score, limitations, FAQ.
* **Acceptance:** Copypasta commands work locally (documented).
* **Prompt:**
  “Write a polished README with command snippets, screenshots (ASCII ok), and a rationale section defining ‘AI test greenwashing’.”

### T-15 LICENSE, Code of Conduct, Contrib Guide

**Objective:** OSS hygiene.

* **Files:** `LICENSE` (MIT), `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`
* **Acceptance:** Lints pass, links valid.
* **Prompt:**
  “Add MIT license, a short code of conduct (Contributor Covenant), and contributing guide with local dev steps.”

### T-16 PyPI packaging

**Objective:** `pipx install greenwash-bench`

* **Files:** `pyproject.toml` (metadata), `build` workflow
* **Acceptance:** Build wheel/sdist; (optional) publish to TestPyPI; verify install and CLI entry point.
* **Prompt:**
  “Configure packaging for PyPI. Create a GitHub release workflow that builds & publishes to TestPyPI on tags prefixed `v*`.”

---

# Phase 6 — Extensibility (optional but valuable)

### T-17 Node/JS adapter (StrykerJS)

**Objective:** Polyglot projects.

* **Files:** `src/greenwash_bench/adapters/js_*.py`
* **Behavior:** Detect `package.json`; run coverage via `c8` or `nyc`; mutation via `stryker run` and parse report; merge into same scoring.
* **Acceptance:** Example JS fixture produces score; adapter auto-selects based on project files.
* **Prompt:**
  “Implement JS adapter that detects Node projects, runs StrykerJS for mutation and c8/nyc for coverage, and maps outputs into our schema.”

---

# Phase 7 — Blog post

### T-18 Draft technical blog (Markdown)

**Objective:** Launch narrative + examples.

* **Files:** `blog/stop-ai-test-greenwashing.md`
* **Outline (provided to Augment):**

  1. *Title:* “Stop AI Test **Greenwashing**: A Practical Benchmark for Model-Generated Tests”
  2. Problem story (passing ≠ tested; mocks lie)
  3. Define **Greenwashing** vs hallucination
  4. The four signals (mutation, coverage, assertion density, mock ratio)
  5. Composite **Greenwashing Score** (formula, bands)
  6. 5-minute quickstart (CLI, CI, badge)
  7. Case study on example repo (before/after improving tests)
  8. Limitations & roadmap (adapters, flakiness, targeted mutants)
  9. Call-to-action (GitHub link, PRs welcome)
* **Acceptance:** Lint clean, internal links to repo paths, image placeholders.
* **Prompt:**
  “Write the blog post in Markdown per outline above. Use concise code blocks. Include a table for score interpretation and a badge snippet.”

### T-19 Add examples for the blog

**Objective:** Reproducible snippets.

* **Files:** `examples/py_miniproject/` (already), plus `examples/reports/` with captured JSON/MD output.
* **Acceptance:** Code blocks in blog reference real files; `make blog-assets` regenerates artifacts.
* **Prompt:**
  “Add a Makefile target `blog-assets` that runs the tool on `examples/py_miniproject` and writes `examples/reports/score.json` and `score.md` used by the blog.”

---

# Phase 8 — Final polish

### T-20 Smoke test in a real repo

**Objective:** Prove value on a public OSS project.

* **Action:** Run locally against a small Python lib (e.g., requests-like clone) and capture score.
* **Acceptance:** Add a short “Real-world demo” section to README with the anonymized results and command used.
* **Prompt:**
  “Run the tool on a small public Python lib locally (no network in CI), capture summarized results, and update README with a ‘Real-world demo’ snippet.”

---

## Reference Prompts (drop-in)

* **Global guardrail (paste at top of tasks when using Augment):**

  ```
  IMPORTANT:
  - Do not implement trivial mocks that make tests pass without verifying behavior.
  - Provide unit tests for pure functions and parsing logic.
  - Use subprocess with timeouts; never hang CI.
  - All outputs must be deterministic or have a deterministic mode.
  - Prefer small, composable modules with docstrings.
  ```

* **Definition of Done (applies to all tasks):**

  * Lints/formatters pass (`pre-commit run --all-files`)
  * `pytest -q` green with ≥90% coverage for our package
  * CLI help works; examples run end-to-end
  * Docs updated for any user-facing option

---

## What you’ll have at the end

* A **pip-installable CLI** + **GitHub Action** that computes a **Greenwashing Score** from:

  * Mutation Score (mutmut / StrykerJS)
  * Coverage (line + branch)
  * Assertion Density
  * Mock Dependency Ratio
* JSON + Markdown reports, a **badge**, and a reproducible **example**.
* A **launch blog post** with a case study and quickstart.

If you want, I can also generate the **initial file templates** (pyproject, cli skeleton, reporters, tests) directly so Augment has concrete starting points — just say the word and I’ll dump those stubs.
