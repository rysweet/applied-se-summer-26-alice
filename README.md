# Applied SE Summer 2026 — Alice.org Projects

Documents and resources for the mentorship sessions for the CMU Applied SE Summer 2026 course, focused on Alice.org projects.

> **Note** — If you are using Windows (native), I recommend you install [WSL (Windows Subsystem for Linux)](https://learn.microsoft.com/en-us/windows/wsl/install). Too many dev tasks don't work as well (or the same) on native Windows. The rest of this guide assumes you are on **macOS**, **Linux**, or **WSL**.

---

## Getting Started

### 1. Set Up GitHub Copilot CLI

I recommend GitHub Copilot CLI as your coding agent. We hope to get Microsoft to donate some capacity for the course, but we also just need to pick one tool and this is what I use most often. It is roughly equivalent to Claude Code and Codex — you could use any of them — but any instructions I share will be specific to Copilot CLI.

- [GitHub Copilot CLI — GitHub Docs](https://docs.github.com/en/copilot/how-to/copilot-cli/copilot-cli-quickstart)
- [Get Started with GitHub Copilot CLI: A Free, Hands-On Course — Microsoft for Developers](https://developer.microsoft.com/blog/get-started-with-github-copilot-cli-a-free-hands-on-course)

### 2. Learn About Alice.org

Go explore the Alice project:

- [About Alice](https://www.alice.org/about/)
- [Get Alice (Download Alice 3)](https://www.alice.org/get-alice/alice-3/)

### 3. Download and Build the Alice 3 Source Code

Clone and build the Alice 3 repository:

- [TheAliceProject/alice3](https://github.com/TheAliceProject/alice3)

> **Heads up** — the `--recurse-submodules` checkout can take a while due to large assets.

---

## Refactoring and Writing Tests for Alice

### What Has Been Done So Far

The [RabbitHole](https://github.com/rysweet/RabbitHole) repo contains a version of Alice 3 that has gone through an agentic coding process to:

- **Refactor** the code into modules under 500 lines each
- **Add tests** to reach over 70% test coverage

Clone it and make sure you can build it locally.

---

## End-to-End Agentic Tests for Alice

The [eatme](https://github.com/rysweet/eatme) repo contains a set of agentic QA tests for Alice. These tests are designed to emulate real activities of **instructors** and **students** using Alice — full end-to-end workflows through the Alice.org resources, not just basic checks.

Clone it and try to build and run the tests.

---

## TypeScript Port of Alice

There is a nascent, agentic-driven TypeScript port of Alice at [alice-web-prototype](https://github.com/rysweet/alice-web-prototype). Clone it and take a look at the approach being taken to bring Alice to the web.

---

## Planning Notes from the Agentic Work

The agentic coding workstreams that built RabbitHole and eatme were planned and tracked in the [drinkme](https://github.com/rysweet/drinkme) repo. It contains:

- Maps of the original Alice codebase
- Plans used during the modernization process

These may be instructive for understanding how the work was approached.

---

## Tools and Presentations

### Agentic Coding Tools

You may be interested in some tools I've built to improve the agentic coding experience. They work with both Claude Code and Copilot CLI:

- [amplihack-rs](https://github.com/rysweet/amplihack-rs) — An agentic coding engineering system that works with many agentic coding TUIs. Includes a wide range of skills and workflows. It leverages:
  - [amplihack-recipe-runner](https://github.com/rysweet/amplihack-recipe-runner) — Rust recipe runner for amplihack; a code-enforced YAML workflow execution engine
  - [amplihack-memory-lib](https://github.com/rysweet/amplihack-memory-lib) — Standalone memory system for goal-seeking agents

### Presentations on Agentic Coding

- [Agentic Coding (Dec 2025)](https://rysweet.github.io/agentic-coding-presentations/talks/agentic-coding-dec-2025/)
- [Recursive Reflective Robots](https://rysweet.github.io/agentic-coding-presentations/talks/recursive-reflective-robots/)
- [O'Reilly: Self-Improving Agents](https://rysweet.github.io/agentic-coding-presentations/talks/oreilly-self-improving-agents/)
