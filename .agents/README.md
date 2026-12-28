<!--
title: '🗃️ AGENTS'
description: 'What the .agents folder holds in every repository, and what only intelligence holds. Read it before you add a file for agents to this repository.'
type: index
keywords: [agent files, repository prompts, repository skills, shared rules, folder index]
-->

<!-- markdownlint-disable MD041 -->

<div align="center">

# 🗃️ AGENTS

<a name="top"></a>

**What AI agents need, beyond the rules in this repository's AGENTS.md.**

_One folder that every tool can share._

</div>

---

## 📂 What Goes Here

| Path         | Holds                                                                            |
| :----------- | :------------------------------------------------------------------------------- |
| `PROMPTS.md` | Ready-made requests to give an agent                                             |
| `skills/`    | One folder for each job that comes back and goes wrong without its steps, if any |

In most repositories, both hold only what that repository alone needs.

---

## 🧠 What Only Intelligence Holds

[intelligence](https://github.com/tannergolden/intelligence) keeps what every repository shares, so
its prompts and skills are the universal ones. Its folder also has:

| Path        | Holds                                                            |
| :---------- | :--------------------------------------------------------------- |
| `AGENTS.md` | The universal rules                                              |
| `hooks/`    | The guard that blocks a tool call one of those rules forbids     |
| `setup/`    | The script that installs all of it on a computer or in the cloud |

---

## 🚫 What Goes Elsewhere

- **A repository's own rules** go in [`AGENTS.md`](../AGENTS.md) at the root, where every tool looks
  for them.
- **Anything universal** goes in `intelligence` and reaches each agent from there. Never copy it
  into another repository.
- **A file that only one tool reads** goes nowhere in a repository. Say it in `AGENTS.md`, or here.

---

## 🔗 See Also

- [Agent Instructions](../AGENTS.md): what an agent must know about this repository.
- [Documentation](../docs/README.md): every page about how this repository works.

---

<div align="center">

**Only what an agent needs, and only once.**

[↑ Back to Top](#top)

<br />

Built with ❤️ by [@tannergolden](https://github.com/tannergolden).

</div>
