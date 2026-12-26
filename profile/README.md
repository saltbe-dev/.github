# Saltbe

**Tools for people who create with AI: safe for your code, made for your craft.**

Saltbe makes open-source tools for developers, designers and makers who work with AI agents.
Two things guide everything we build:

- **Security first.** Your code, your secrets and your machine stay yours. Agents work in
  sealed boxes, every tool they call is checked, and nothing leaves without you.
  That is [Brine](https://github.com/saltbe-dev/brine) and
  [Gunter](https://github.com/saltbe-dev/gunter).
- **Made for creators.** Design, photo, video and code, by talking and pointing, with an AI
  that remembers your project. That is [Vicent](https://github.com/saltbe-dev/vicent) and
  Chip.

Everything runs on your own computer, with the AI subscriptions and keys you already have.
No data of yours on our servers unless you choose it.

## Projects

| | Project | What it does | License |
|---|---|---|---|
| 🧂 | **[Brine](https://github.com/saltbe-dev/brine)** | The isolation layer: AI coding agents in sealed boxes, steered from the browser, the desktop app or your phone. | AGPL-3.0 |
| 🛡️ | **[Gunter](https://github.com/saltbe-dev/gunter)** | The guard: an MCP firewall that checks every tool before it gets in, and every app before it ships. | AGPL-3.0 |
| 🎨 | **[Vicent](https://github.com/saltbe-dev/vicent)** | An AI creative copilot: design, photo and video, edited by talking and pointing. Free. | AGPL-3.0 |
| 🧠 | **Chip** | Associative memory for your agents, so they remember the project and spend fewer tokens. A Saltbe account feature inside Brine; your notes stay on your computer unless you choose the cloud. | Paid |

## Brine: an isolation layer, not another orchestrator

<p align="center">
  <img src="brine-isolation.gif" alt="Three AI coding agents work in sealed boxes; one tries to read your SSH key and is stopped; finished work comes back as a reviewed pull request" width="820">
</p>

Most tools that run AI coding agents are about running *more* of them. Brine is about running
them **safely**. An agent like Claude Code, Codex or Gemini CLI works best with wide
permissions: it installs packages, runs scripts, edits anything. On your own machine that
means it can also read your SSH keys, your `.env` files, your other projects, and push
whatever it likes. Brine draws a wall around each one.

- **A sealed box per agent.** Its own container and its own copy of the project. Read-only
  system, no Linux capabilities, no root, limits on CPU, memory and processes. It cannot see
  the rest of your disk, the other agents, or Brine itself.
- **Your secrets stay out.** Sign-ins and API keys live in an encrypted vault, and never
  appear in a container's settings, logs or arguments. Terminal output is scrubbed of
  secrets before it is stored or shown.
- **Your repository stays untouched.** The agent works on a copy. Its work comes back only
  as a branch you review, with checkpoints and one-tap undo, and it is scanned for secrets
  before it becomes a pull request.
- **A hostile repo can't reach your machine.** Brine's own git ignores a repository's hooks
  and fsmonitor, so opening a project does not run its code on your computer.
- **Risky moves wait for you.** Approvals for dangerous actions, an MCP firewall
  ([Gunter](https://github.com/saltbe-dev/gunter)) on every tool call, and an audit log of
  everything.

So you can give an agent full freedom inside its box, and keep the final say over what
leaves it. And yes, it still runs them side by side, and you can watch them from your phone.

## Who it is for

If you want one big shared box where your agents have `sudo` and every tool, for fast
day-to-day work on your own projects, there are tools built for exactly that, and they will
feel quicker. Brine is for when what is at stake is sensitive:

- **Work that has to pass a heavy audit.** Every action is recorded, risky ones wait for an
  approval, and nothing reaches the main branch without a review.
- **Environments that must stay isolated.** One sealed box per agent, apart from your
  machine, your secrets and each other.
- **Client and company code**, which must not leak or change without a review.
- **Repositories you did not write**: opening a project does not run its code on your machine.
- **Agents working on their own** (Autopilot), where you only review what comes back.

## Why it exists

> Brine was built out of need. Day to day, I use Claude directly and a broader tool for quick
> work on my own projects. But when it is time to commit to main, or to touch anything
> sensitive, Brine is my best friend.
>
> — the maintainer

## Get started

Start with [Brine](https://github.com/saltbe-dev/brine#install): one command, then Gunter,
Vicent and Chip are a click away inside it.

## Contributing

Issues and pull requests are welcome. Report security issues privately, through
**Security → Report a vulnerability** on the repository, never in a public issue.
