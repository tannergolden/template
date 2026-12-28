<!--
title: '🧩 REPOSITORY TEMPLATE'
description: 'The starting point for every repository on this account: the root files each one holds and the callers that run the shared workflows. Read it before you make a repository from this template, then rewrite it for that repository.'
type: index
keywords: [starter, scaffold, use this template, root files, callers, shared workflows]
-->

<!-- markdownlint-disable MD041 -->

<div align="center">

# 🧩 REPOSITORY TEMPLATE

<a name="top"></a>

**The files every repository on this account starts with.**

_Every repository starts from the same place._

</div>

---

## 💡 What It Is

This template holds only what every repository on this account needs, whatever its language:

- **The root files**: `.editorconfig`, `.gitattributes`, `.gitignore`, `CODEOWNERS` and this README.
- **A blank [`AGENTS.md`](AGENTS.md)**, the layout for what AI agents must know about one repository.
  It sets no rules of its own.
- **A blank [`.agents/PROMPTS.md`](.agents/PROMPTS.md)**, the layout for prompts that only one
  repository needs. It holds none.
- **The callers** in `.github/workflows/`, which run the shared workflows in
  [`.github`](https://github.com/tannergolden/.github) at a release's version tag.
- **Dependabot's settings**, which raise those tags to each later release.
- **The groups for release notes**, in `.github/release.yml`.
- **A [docs index](docs/README.md)** and a folder for each kind of page, with what goes in it.

Everything else comes from elsewhere. `.github` serves the code of conduct, the contributing,
security and support guides, and the issue, discussion and pull request forms. A repository made
from this template uses them with nothing to copy.

---

## 🚀 Quick Start

A repository starts on `Experimental`, and moves to `Development` once its first version works.

1. **Make the repository.** Choose **Use this template**, then **Create a new repository**, and
   leave **Include all branches** off. Branches copied from a template share no history, so no pull
   request could join them.
2. **Reword the first commit**, in a fresh clone. GitHub names it `Initial commit`, which is not a
   Conventional Commit. Keep the commit itself, since it holds these files:

   ```bash
   git commit --amend --gpg-sign --signoff -m "chore(repository): 🌱 start from the template" -m "It brings the files every repository on this account starts with."
   ```

3. **Cut the long-lived branches** from that commit, before anything is merged. The same push
   replaces the first commit on GitHub, so do it before the settings are applied:

   ```bash
   git push --force-with-lease origin HEAD:refs/heads/Experimental HEAD:refs/heads/Development HEAD:refs/heads/Preview HEAD:refs/heads/Release
   ```

4. **Make `Experimental` the default branch**, in the repository's settings.
5. **Apply the account's settings.** Run the
   [Repository Settings Workflow](https://github.com/tannergolden/.github/blob/HEAD/docs/operations/Repository-Settings-Workflow.md)
   from `.github` with only this repository named, first to report and then to apply. It sets the
   rulesets and creates the labels the callers use. Its summary lists what to set by hand.
6. **Apply them once more** in a public repository, after CodeQL's first analysis has finished.
   Until then, a serious CodeQL alert does not block a merge.
7. **Rewrite this README** in the first pull request: what the repository does, where to get help,
   and the commands that set it up, lint, test and build it. In the same pull request, fill in
   [`AGENTS.md`](AGENTS.md) and [`.agents/PROMPTS.md`](.agents/PROMPTS.md), and make the changes
   [Fitting It To The Repository](#-fitting-it-to-the-repository) lists.
8. **Build there.** Once the first version works, promote `Experimental` into `Development` by pull
   request, then make `Development` the default branch. That promotion happens once.

[Branching Strategy & Workflow](https://github.com/tannergolden/standards/blob/HEAD/docs/distribution/Branching-Strategy-&-Workflow.md)
says what each branch is for.

---

## 🔧 Fitting It To The Repository

- **To grant a license**, add a `LICENSE` file and pass its SPDX identifier, such as `MIT`, as
  `expected-license` in both `pull-request.yml` and `push.yml`. Then change the License section and
  the footer of the README, which say all rights are reserved.
- **For a private repository**, remove the `dependency-review` job from `pull-request.yml`, since
  GitHub cannot run it there. The daily `cron` in `schedule.yml` may name one day of the week
  instead, to save Actions minutes. Undo both on every long-lived branch before it goes public.
- **For a repository that never releases**, remove `release-tag.yml` and `.github/release.yml`. Pass
  `release-label: ''` to `issue-status` in both `tracking.yml` and `schedule.yml`, or each fixed
  issue waits for a release that never comes.
- **For a repository with code**, add a workflow of its own beside the callers for its `lint`,
  `test` and `build` jobs, and an entry in `.github/dependabot.yml` for its packages. Apply the
  settings again once that workflow is on the default branch, so its jobs are required.

[Calling The Workflows](https://github.com/tannergolden/.github/blob/HEAD/docs/distribution/Calling-The-Workflows.md)
explains each caller, and every input it can pass.

---

## 🪞 Keeping In Step

A repository takes nothing from a later change here, so it falls behind until someone brings the
change across. This table says what is the same in every repository, and what each one makes its own:

| File                                                          | The same everywhere                                                                                                                     | Each repository's own                                                                                     |
| :------------------------------------------------------------ | :-------------------------------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------- |
| `.editorconfig`, `.gitattributes`, `.gitignore`               | Every line here                                                                                                                         | Lines for its own languages, file types and build output, added below                                     |
| `CODEOWNERS`                                                  | The owner's line                                                                                                                        | More owners, once it has them                                                                             |
| Callers in `.github/workflows/`                               | The names, events, permissions and jobs, and the release each call pins, or a later one                                                 | The inputs under `with:`, and what [Fitting It To The Repository](#-fitting-it-to-the-repository) changes |
| `.github/dependabot.yml`                                      | The `github-actions` entry                                                                                                              | An entry for each kind of package it uses                                                                 |
| `.github/release.yml`                                         | All of it, where the repository releases                                                                                                | Nothing                                                                                                   |
| `docs/README.md`                                              | All but the rows of Where To Start, and the index, which is written from the pages                                                      | Its pages                                                                                                 |
| The README of `.agents/`, `tests/` and each folder in `docs/` | All but the index, which is written from the pages. Copy the one for `tests/` from [`.github`](https://github.com/tannergolden/.github) | Its pages                                                                                                 |
| `README.md`, `AGENTS.md`, `.agents/PROMPTS.md`                | The layout                                                                                                                              | Every word that describes the repository                                                                  |

Anything a repository holds that this template does not is its own, and is never a difference to
remove.

---

## 📚 Documentation

The [documentation](docs/README.md) says how each part of this repository works, and links to the
standard behind it. [Prompts](.agents/PROMPTS.md) holds ready-made requests to give an AI agent for
work that only this repository has.

---

## 💬 Getting Help

- **Ask a question or suggest a change** in this repository's
  [Discussions](https://github.com/tannergolden/template/discussions), as the
  [support guide](https://github.com/tannergolden/.github/blob/HEAD/.github/SUPPORT.md) says.
- **Report a vulnerability privately**, as the
  [security policy](https://github.com/tannergolden/.github/blob/HEAD/.github/SECURITY.md) says,
  never in an issue or a discussion.
- **[@tannergolden](https://github.com/tannergolden) maintains it.**

---

## 🔖 Releases

This template has no releases, and nothing is promoted past `Development` unless it ships something.
**Use this template** copies the default branch as it stands, and a repository
takes nothing from a later change.

A repository made from it that does ship something keeps `release-tag.yml` and follows
[Releases & Versioning](https://github.com/tannergolden/standards/blob/HEAD/docs/distribution/Releases-&-Versioning.md).

---

## ✅ Checks

Nothing here is installed, built or run, so there is no command to run before a push. The callers
run the shared checks on each pull request.

---

## 📜 License

No license is granted: all rights reserved. Under GitHub's Terms of Service, other GitHub users can
still view and fork this public repository, as GitHub's page _Licensing a repository_ explains.

---

## 🔗 See Also

- [Repository Defaults](https://github.com/tannergolden/.github): the community files and shared
  workflows behind every repository.
- [Callers](https://github.com/tannergolden/.github/blob/HEAD/docs/references/Callers.md): what each
  caller runs, and what it grants.

---

<div align="center">

**Start here, and add only what the repository needs.**

[↑ Back to Top](#top)

<br />

Built with ❤️ by [@tannergolden](https://github.com/tannergolden). All rights reserved.

</div>
