<!-- markdownlint-disable MD041 -->

<div align="center">

# 🤖 Agent Instructions

<a name="top"></a>

**How an agent works in this repository.**

_Write down what is true here, and link to what is true everywhere._

</div>

---

## 🚀 Start Here

The [README](README.md) says what this repository is for and how to set it up. Its community files
and shared workflows come from [`.github`](https://github.com/tannergolden/.github), and the rules
behind them are the account's [standards](https://github.com/tannergolden/standards).

> [!IMPORTANT]
> This file is a starting copy. In a repository made from the template, the first pull request
> replaces each **Fill in** line with that repository's own facts, or removes it, and then removes
> this note. In the template itself, leave the lines as they are.

- **Fill in:** what this repository is, in one sentence, and what an agent must know before it
  changes anything.

---

## 📖 Read First

| Before you change                                  | Read                                                                                            |
| :------------------------------------------------- | :---------------------------------------------------------------------------------------------- |
| Anything, before your first commit or pull request | The [contributing guide][contributing] and the [pull request template][template]                |
| A page in `docs/`, or the README                   | [Documentation](docs/README.md) and [Document Styling & Formatting][styling]                    |
| Anything that needs research first                 | [Research](docs/research/README.md), for a report that already answers it and how to save yours |
| A caller in `.github/workflows/`                   | [Calling The Workflows][calling]                                                                |
| This file                                          | [Agent Instruction Files][agent-files]                                                          |
| **Fill in:** each kind of change made only here    | The page to read before making it                                                               |

[contributing]: https://github.com/tannergolden/.github/blob/HEAD/.github/CONTRIBUTING.md
[template]: https://github.com/tannergolden/.github/blob/HEAD/.github/pull_request_template.md
[styling]: https://github.com/tannergolden/standards/blob/HEAD/docs/technical/Document-Styling-&-Formatting.md
[calling]: https://github.com/tannergolden/.github/blob/HEAD/docs/distribution/Calling-The-Workflows.md
[agent-files]: https://github.com/tannergolden/standards/blob/HEAD/docs/introduction/Artificial-Intelligence.md#-agent-instruction-files

---

## ✅ Checks

No command here runs the checks: the callers in `.github/workflows/` run them on each pull request.
A change is done when every one of them passes.

- **Fill in:** the commands that lint, test and build this repository. List only the ones you ran
  and saw pass.

---

## 📌 Always

- **Change a page in the same commit as what it describes**, and list each page you add in
  [Documentation](docs/README.md).
- **Call a shared workflow at a release's version tag**, never at a branch. Dependabot raises the
  tag to each later release.
- **Fill in:** each rule for every change that holds only here.

---

## ✋ Ask First

- **Adding, changing or removing a caller**, since the callers decide what is checked before a merge.
- **Fill in:** what else waits for the owner's approval here.

---

## 🚫 Never

- **Add another tool's instruction file**, such as `CLAUDE.md` or `GEMINI.md`. Agents read this file,
  and any skill that belongs only to this repository goes in `.agents/skills/`.
- **Copy a community file from `.github`**, such as the contributing guide. GitHub shows the copy in
  place of the shared one, and the copy goes stale.
- **Fill in:** what else no agent does here.

---

## 🔧 Overrides

None.

---

<div align="center">

**The facts of this repository, and nothing it shares.**

[↑ Back to Top](#top)

</div>
