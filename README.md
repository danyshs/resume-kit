# resume-kit

A Claude Code plugin that checks a LaTeX resume against a job posting the way a screener reads it. Scripts do the sharp checks (keywords, dates, page fit), voted agent runs do the judgment calls, and every number and date on the resume must trace to your own evidence file.

## Install

    claude plugin marketplace add danyshs/resume-kit
    claude plugin install resume-kit@resume-kit

Needs python3 or uv, and a LaTeX build (`latexmk`). Start a new Claude Code session afterwards.

It used to ship in [agent-kit](https://github.com/danyshs/agent-kit). If you installed it from there, run `claude plugin uninstall resume-kit@agent-kit` first.

## Use

- `/resume-setup` once per resume: it asks you questions in batches and builds the evidence file every claim is checked against. Run it again to answer open questions or add facts; `/resume-setup prefill` drafts facts from your sources for you to confirm.
- `/resume check` gives one report and changes nothing.
- `/resume` runs the fix-then-polish loop on the newest posting; `/resume <posting>` picks one.
- `/resume express` runs the cheaper automatic pass.

## Parts

| Part | Files | When it runs |
|---|---|---|
| Skills | `skills/resume/`, `skills/resume-setup/` | When you type `/resume` or `/resume-setup` |
| Agents | `agents/resume-scorer.md` | Read-only. Scores the resume on the judgment rules a script can't check; five runs per round, voted |
| | `agents/resume-judge.md` | Read-only. Shown two versions as A and B, picks the one a screener would rather interview; up to ten runs per change |
| | `agents/resume-variant.md` | Read-only. Proposes bullet rewrites using only facts in your evidence file |
| Helper scripts | `scripts/` | When a skill runs them: parsing, rule and keyword checks, voting, reports |
| Data | `data/` | The rules ledger, section headings and the agents' output schemas |
| LaTeX | `tex/resumekit.sty` | Copied next to your resume by `/resume-setup` |

## Files it writes

`<resume>.resumekit.json` next to the resume; a folder per posting, with `runs/`; and `.resumekit-venv/` when you don't use uv.

## Checks

    ruff check . && ruff format --check .
    pyright --warnings

`typings/` holds stubs for the third-party packages the scripts use; see its README.

## Licence

Apache-2.0, see [LICENSE](LICENSE).
