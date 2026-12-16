# See what your AI agent did beyond the diff.

You asked for a typo fix. **Would you know if your agent also read your `.env`?**

![A synthetic example. Git shows a one-letter fix in README.md. Flowveil shows the same agent reading .env and sending 512 bytes a second later.](https://raw.githubusercontent.com/Flowveil/.github/main/profile/session.svg)

Flowveil puts **file access, child processes, and network activity** on a local timeline. Follow the agent you already use, including the tools it starts. No account, cloud service, or AI tokens required.

**Did the agent send your secrets?** The example shows a read followed by a network send. The contents of that send are unknown. The read alone is a reason to check whether the agent needs access to that file.

## What you can review

- **Which private files did it read?** Flag reads under paths you choose, even if the process never sends a byte.
- **Which tool accessed them?** Trace each observation back to the agent or one of its helpers.
- **What happened next?** Review nearby network events in the same timeline.

## Early preview

**Linux x86_64** records selected operations for a command you launch and its descendants. **macOS** samples a running process tree and charts open files, connected peers, and processes. Snapshots can miss brief activity, and an open file alone can’t confirm a read.

You can exclude routine file activity before saving a report.

[Share a use case](https://github.com/Flowveil/.github/issues/new) · [Apache License 2.0](https://github.com/Flowveil/.github/blob/main/LICENSE)
