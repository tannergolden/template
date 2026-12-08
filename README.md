<!--
title: '🧩 REPOSITORY TEMPLATE'
description: 'The starting point for every new repository on this account: the root files every repository holds and the callers that run the shared workflows. Read it before you make a repository from this template, then rewrite it for that repository.'
type: index
keywords: [repository template, new repository, root files, callers, shared workflows]
-->

<!-- markdownlint-disable MD041 -->

<div align="center">

# 🧩 REPOSITORY TEMPLATE

<a name="top"></a>

**The files every new repository on this account starts with.**

_Every repository starts from the same place._

</div>

---

## 💡 What It Is

This template holds only what every repository on this account needs, whatever its language:

- **The root files** Repository Hygiene requires: `.editorconfig`, `.gitattributes`, `.gitignore`,
  `CODEOWNERS` and this README.
- **The six callers** that run the shared workflows in
  [`.github`](https://github.com/tannergolden/.github), each pinned to the same commit, with the
  `zizmor.yml` that lets those pins through Workflow Lint.
- **Dependabot's settings**, which watch those pins for a newer release.
- **An empty [docs index](docs/README.md)** for the repository's own pages.

Everything else comes from elsewhere. `.github` serves the code of conduct, the contributing,
security and support guides, and the issue, discussion and pull request forms, so a repository
made from this template uses them with nothing to copy. Build and test steps differ by language, so
each repository adds its own.

---

## 🚀 Quick Start

1. **Make the repository.** On this repository's page, choose **Use this template**, then **Create a
   new repository**, and leave **Include all branches** off. The new repository starts with one
   commit holding these files; branches copied from a template share no history, so no pull
   request could join them. Create its other long-lived branches from that first commit.
2. **Set it up.** Run the
   [Repository Settings workflow](https://github.com/tannergolden/.github/blob/HEAD/docs/operations/Repository-Settings-Workflow.md)
   in `.github` to give it the settings, rulesets and labels every repository carries.
3. **Rewrite this README** for the new repository: what it does, and the commands that set it up,
   lint, test and build it. An agent with no instruction file of its own reads the README first.
4. **Add its own checks.** A workflow of its own, beside the callers, runs its lint, tests and
   build.

---

## 🛠️ Changing The Defaults

- **To grant a license**, add a `LICENSE` file and set `expected-license` to its SPDX identifier in
  `pull-request.yml` and `push.yml`.
- **For a private repository**, remove the `dependency-review` job from `pull-request.yml`. GitHub
  cannot run dependency review in a private repository on a personal account, so the job would
  only list as skipped.
- **To move to a new `.github` release**, change every pinned commit and its version comment
  together, as
  [Caller Layout](https://github.com/tannergolden/.github/blob/HEAD/docs/distribution/Caller-Layout.md)
  explains.

---

## 📜 License

No license is granted: all rights reserved. Under GitHub's Terms of Service, other GitHub users can
still view and fork this public repository, as GitHub's page _Licensing a repository_ explains.

---

## 🔗 See Also

- [Community Health Defaults](https://github.com/tannergolden/.github): the files and shared
  workflows every repository shares.
- [Caller Layout](https://github.com/tannergolden/.github/blob/HEAD/docs/distribution/Caller-Layout.md):
  what each caller here runs, and how it is pinned.
- [Documentation](docs/README.md): this repository's own pages.

---

<div align="center">

**Start here, and add only what this repository needs.**

[↑ Back to Top](#top)

<br />

Built with ❤️ by [@tannergolden](https://github.com/tannergolden). All rights reserved.

</div>
