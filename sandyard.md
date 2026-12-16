# Sandyard: how I built a safety launcher for coding agents with coding agents

*December 2026 · [github.com/atlas-shipyard/sandyard](https://github.com/atlas-shipyard/sandyard) · version 0.1, in development*

## The problem

Coding agents like Claude Code and Codex are most useful when you stop approving every step. But an agent running with prompts off can read your SSH keys, reach any server, run away with memory, or push something you didn't review. The usual answers are a full virtual machine or a hand-built container, and both are heavy for everyday work on a laptop or a small server.

I wanted the walls outside the agent, with no VM and no extra user account, and with the owner always deciding what lands.

## What Sandyard does

`sandyard run claude` starts the agent in a **yard**: a closed workspace with its own Git copy of the project.

- **Files:** the agent sees only its copy. Your home folder and other projects are hidden, Git hooks and agent config are locked, and uncommitted files stay out until you admit them.
- **Network:** only HTTPS servers on the yard's list are reachable (`sandyard allow registry.npmjs.org`). Plain HTTP and private or local addresses are refused, and every decision is logged outside the yard.
- **Resources:** each yard runs as a `systemd --user` service with memory, CPU, process, disk and time limits, so unattended runs stop cleanly.
- **Review:** the agent commits only inside its copy. `sandyard diff` shows the changes with security-sensitive files first, and `sandyard land` fast-forwards them onto your branch. You push yourself.
- **Fail closed:** `sandyard check` tests every protection on the machine, and if one is missing Sandyard refuses to start rather than pretend.

<p align="center">
  <img src="assets/yard.svg" width="100%" alt="How a yard is built, outside in: a systemd user service with memory, CPU, process and time limits; a supervisor; a private user and network namespace; bubblewrap with an empty root; nono with Landlock and seccomp; a starter; then the agent working in its own Git copy. A network filter lets only allowlisted HTTPS servers through and refuses plain HTTP and private addresses.">
</p>

Under the hood it layers bubblewrap (outer wall), a pinned and SHA-256-verified `nono` sandbox (Landlock, seccomp), a per-yard network filter and a private network namespace. It ships presets for Claude Code and Codex, and `--` runs any other CLI agent.

## How it was built

I ran the project the way I'd run an agentic team for a client:

1. **Research and requirements first.** Agents wrote research reports on the sandbox landscape, Linux and macOS isolation, network filtering and microVMs, with a separate review pass on the main ones, before I approved the product requirements and plan. One key decision came from that research: build a thin launcher on top of an existing sandbox instead of a full sandbox of our own.
2. **Agents write, a different model checks.** Coding agents work only on branches and open pull requests. A second model reads each diff, runs the checks, and switches each protection off in a throwaway copy to confirm its test turns red. Agents never merge; I do.
3. **Proof-based tests.** Every security test runs the same attempt outside the yard and expects it to succeed, asserts the exact error inside (for example `EACCES`, not just "non-zero"), and checks from outside that nothing is left running.
4. **Built privately, published on purpose.** The code is built in a private repository and copied to the public one by a script with an explicit list of public files, so nothing private leaks.

<p align="center">
  <img src="assets/pipeline.svg" width="100%" alt="The workflow: 1. Spec, reviewed first. 2. Coding agent writes on a branch. 3. A second model checks every change. 4. Human review. 5. Merge, by the owner only. Then the next task starts.">
</p>

In the first three days that meant 86 pull requests, 47 of them merged, and about 32,000 lines of Rust with 44,000 lines of tests.

## What I'd bring to your team

The same approach works outside Sandyard: clear specs, agents on short leashes, a second reviewer that proves the work, and a human who decides what ships. I help teams set this up for .NET, Python, AWS and Azure projects.

<p align="center">
  <a href="https://www.linkedin.com/in/amine24h"><img src="assets/cta.svg" width="100%" alt="Let's build something. Connect on LinkedIn: linkedin.com/in/amine24h"></a>
</p>

[Connect on LinkedIn](https://www.linkedin.com/in/amine24h) · [Back to my profile](https://github.com/Amine24h)
