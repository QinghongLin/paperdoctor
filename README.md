<p align="center">
  <img src="assets/logo.png" alt="PaperDoctor logo" width="80">
</p>

<h1 align="center">PaperDoctor</h1>

<p align="center"><b>Evidence-grounded and actionable feedback for scientific papers in progress.</b></p>

<p align="center">
  <a href="https://arxiv.org/abs/2609.16995">Paper</a> ·
  <a href="https://paperdoctor.github.io">Website</a> ·
  <a href="https://github.com/QinghongLin/paperdoctor/issues">Issues</a> ·
  <a href="LICENSE">MIT License</a> ·
  <a href="https://arxiv.org/pdf/2609.16995">arXiv PDF</a>
</p>

<p align="center">
  <img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-blue">
  <img alt="Python 3.7+" src="https://img.shields.io/badge/python-3.7%2B-blue">
  <img alt="Status: research preview" src="https://img.shields.io/badge/status-research%20preview-orange">
</p>

PaperDoctor checks a draft paper against the evidence that is supposed to support it: the writing, the code, the math, the experiments, the related work, the bibliography, and the visual layout. Every finding lands in one interactive report, with a quote you can jump back to on the page.

<p align="center">
  <img src="assets/interface.png" alt="PaperDoctor interface" width="100%">
</p>

Each stage is an [agent skill](skills/) (`SKILL.md`) backed by a small set of Python tools in [`tools/`](tools/). Everything produced for one paper stays under a single `papers/<paper_dir>/` directory.

## Features

- Extracts explicit and implicit claims, then checks each one against the evidence it names.
- Compares implementation claims with the actual codebase, and theoretical claims with the paper's own arguments.
- Checks novelty and citation facts against published literature, and checks that each reference exists.
- Reviews experiment design and, only after you approve it, can run a reproduction and compare numbers.
- Flags writing, layout, figure, and table problems on the rendered pages.
- Renders a three-panel HTML report: PDF pages, code viewer, and findings that link both ways.

## Workflow

```text
prepare-paper                                    → metadata/
      │
      │  Phase 1 (parallel)
      ├── read-claim ──→ reports/check_claim.json
      ├── read-txt   ──→ reports/check_txt.json
      ├── read-vis   ──→ reports/check_vis.json
      ├── read-bib   ──→ reports/check_bib.json
      │
      │  Phase 2 (parallel, after read-claim)
      ├── read-code   ──→ reports/check_code.json
      ├── read-theory ──→ reports/check_theory.json
      ├── read-prior  ──→ reports/check_prior.json
      ├── read-exp    ──→ reports/check_exp.json
      │
      │  Phase 3 (manual, requires user approval)
      └── run-exp     ──→ updates reports/check_exp.json
      │
      │  Report (after Phase 2, or after Phase 3)
      └── vis-preview ──→ display/paperdoctor.html
```

## Skills

| Skill | Input | Output | What it does |
|---|---|---|---|
| [prepare-paper](skills/prepare-paper/SKILL.md) | PDF + codebase | `metadata/` | Parse the PDF to markdown, render page images, index the code |
| [read-claim](skills/read-claim/SKILL.md) | paper text | `reports/check_claim.json` | Extract verifiable claims (explicit, implicit, cross-reference) |
| [read-txt](skills/read-txt/SKILL.md) | paper text | `reports/check_txt.json` | Check writing quality: grammar, typos, phrasing, terminology |
| [read-code](skills/read-code/SKILL.md) | check_claim.json + code | `reports/check_code.json` | Verify `code` claims against the codebase |
| [read-theory](skills/read-theory/SKILL.md) | check_claim.json + paper text | `reports/check_theory.json` | Verify `theoretical` claims: math, proofs, formal arguments |
| [read-prior](skills/read-prior/SKILL.md) | check_claim.json + web | `reports/check_prior.json` | Verify `related_work` claims: baselines, novelty, cited facts |
| [read-bib](skills/read-bib/SKILL.md) | references.json + web | `reports/check_bib.json` | Verify that each cited reference exists |
| [read-exp](skills/read-exp/SKILL.md) | check_claim.json + README | `reports/check_exp.json` | Review experiment design and prioritize a reproduction plan |
| [read-vis](skills/read-vis/SKILL.md) | page images | `reports/check_vis.json` | Check layout, figures, tables, and spacing |
| [run-exp](skills/run-exp/SKILL.md) | check_exp.json + check_code.json | updates `reports/check_exp.json` | Create an environment, run experiments, compare against paper numbers |
| [vis-preview](skills/vis-preview/SKILL.md) | all check_*.json + PDF | `display/paperdoctor.html` | Three-panel HTML report: PDF pages, code viewer, findings |

## Quick start

Load [`skills/`](skills/) in an agent that reads Agent Skills (Claude Code and compatible runners). From the repository root, with the paper and its code under `papers/my_paper/`:

```text
/prepare-paper papers/my_paper

# Phase 1 (parallel)
/read-claim papers/my_paper      # ─┐
/read-txt papers/my_paper        #  ├─ parallel
/read-vis papers/my_paper        #  │
/read-bib papers/my_paper        # ─┘

# Phase 2 (parallel, after read-claim)
/read-code papers/my_paper       # ─┐
/read-theory papers/my_paper     #  ├─ parallel
/read-prior papers/my_paper      #  │
/read-exp papers/my_paper        # ─┘

# Phase 3 (requires your approval — do not start this automatically)
/run-exp papers/my_paper

# Report (after Phase 2, or after Phase 3)
/vis-preview papers/my_paper
```

Open `papers/my_paper/display/paperdoctor.html` in a browser when the last step finishes.

`run-exp` executes the paper's own code. Read the plan in `reports/check_exp.json` and confirm it before you let that skill run.

## Install

Python 3.7 or newer. PDF page rendering uses PyMuPDF by default, so no system packages are needed. `requirements.txt` lists the runtime dependencies; optional extras are commented out there.

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### API keys

PDF parsing uses third-party services. Bring your own credentials and export them. This repository does not ship any keys.

```bash
# Mathpix (preferred parser) — https://mathpix.com
export MATHPIX_APP_ID="your-app-id"
export MATHPIX_APP_KEY="your-app-key"

# MinerU (fallback parser) — https://mineru.net
export MINERU_API_TOKEN="your-token"
```

`tools/api_mathpix.py` also accepts `--app-id` and `--app-key` instead of the environment variables.

`read-bib` and `read-prior` need an agent with web search. They do not call a separate API key in this repo.

## Tools

The skills call these helpers. You can also run them directly.

| Tool | Usage |
|---|---|
| [`api_mathpix.py`](tools/api_mathpix.py) | Parse a PDF to markdown via Mathpix: `python tools/api_mathpix.py papers/xxx/paper.pdf` |
| [`api_mineru.py`](tools/api_mineru.py) | MinerU fallback parser: `python tools/api_mineru.py -p paper.pdf -o papers/xxx/metadata` |
| [`organize_paper.py`](tools/organize_paper.py) | Build `metadata/paper/full.md`, `references.json`, and `sections/`: `python tools/organize_paper.py --paper-file paper.pdf` |
| [`pdf_render.py`](tools/pdf_render.py) | Render PDF pages to PNGs: `python tools/pdf_render.py paper.pdf` |
| [`code_analyzer.py`](tools/code_analyzer.py) | Index a codebase with tree-sitter: `python tools/code_analyzer.py <repo> --output papers/xxx/metadata/code/index.json` |
| [`pdf_search.py`](tools/pdf_search.py) | Locate quotes in a PDF: `python tools/pdf_search.py paper.pdf quotes.json` |
| [`merge_reports.py`](tools/merge_reports.py) | Merge every `check_*.json` into `review.json`: `python tools/merge_reports.py papers/xxx` |
| [`build_review.py`](tools/build_review.py) | Build the vis-preview report: `python tools/build_review.py papers/xxx` |

## Repository layout

```text
paperdoctor/
├── skills/              # One SKILL.md per stage
│   ├── prepare-paper/
│   ├── read-claim/
│   ├── read-txt/
│   ├── read-code/
│   ├── read-theory/
│   ├── read-prior/
│   ├── read-bib/
│   ├── read-exp/
│   ├── read-vis/
│   ├── run-exp/
│   └── vis-preview/
├── tools/               # Python helpers called by the skills
├── papers/              # Per-paper inputs and outputs (metadata/, reports/, display/)
├── assets/
├── requirements.txt
└── LICENSE
```

A finished paper directory looks like this:

```text
papers/<paper_dir>/
├── <paper>.pdf
├── metadata/            # parsed markdown, page images, code index
├── reports/             # check_*.json from each read-* skill
└── display/             # paperdoctor.html
```

## Contributing

Issues and pull requests are welcome, including a new check, a clearer skill prompt, or a fix to one of the tools.

- Open an [issue](https://github.com/QinghongLin/paperdoctor/issues) before a large change so the scope is agreed.
- Keep a skill's contract in its `SKILL.md`: inputs, outputs, and the JSON report it writes.
- Put deterministic work in `tools/` rather than inside the prompt. A skill should stay short enough to read in one sitting.
- Do not commit API keys, parsed papers, or generated `papers/*/reports`.

## Citation

If you use PaperDoctor in your work, please cite the paper:

```bibtex
@article{lin2026paperdoctor,
  title   = {PaperDoctor: Evidence-Grounded and Actionable Feedback for Scientific Papers in Progress},
  author  = {Lin, Kevin Qinghong and Hu, Siyuan and Lu, Pan and Chen, Yu and Chen, Yanzhe and Queen, Owen and Chen, Yupeng and Yu, Jialin and Yu, Junchi and Ding, Zifeng and Ji, Yuanfeng and Liu, Sheng and Gu, Jindong and Li, Linjie and Shou, Mike Zheng and Torr, Philip and Zou, James},
  journal = {arXiv preprint arXiv:2609.16995},
  year    = {2026}
}
```

## License

Released under the [MIT License](LICENSE).
