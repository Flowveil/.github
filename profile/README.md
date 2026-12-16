![Flowveil — See what your AI does on your computer.](https://raw.githubusercontent.com/Flowveil/.github/main/profile/flowveil.svg)

**Did your AI agent access more than it needed to?**

Flowveil is a local activity monitor for AI agents. It helps you see which files an agent accessed, which programs it started, and where it connected. You can review that activity before deciding how much access to give it next time.

[How it works](#how-it-works) · [Privacy](#privacy) · [Platform support](#platform-support) · [Give feedback](https://github.com/Flowveil/.github/issues/new)

## Why Flowveil?

Permissions tell you what an agent *can* access. The chat tells you what it *says* it did. The tools it runs can access files and open connections that never appear in the conversation.

Flowveil follows the agent and its child processes through the operating system. That gives you a way to check activity independently of the agent’s own logs. You can use the same approach across agents without installing a plugin for each one.

## How it works

**Choose what to watch.** Select a running process on macOS or launch a command under Flowveil on Linux. Set a time limit and use an optional allowlist to exclude routine file activity before Flowveil saves it.

**Decide what deserves attention.** Mark files and folders as sensitive. Flowveil highlights confirmed reads from those paths, even if the process never sends a byte.

**Follow the evidence.** In the offline report, jump from a finding to the events behind it. Check which process acted, what happened next, and where the recording has gaps.

### What counts as unusual?

That depends on the task. Flowveil uses the paths you mark as sensitive and the sequence of events to identify activity worth reviewing. It flags when the same process reads a sensitive file and then sends data within the time window you set. You decide whether that access was appropriate.

An open file alone doesn’t prove a read. A byte count can’t tell you what was sent. The report keeps the original observations alongside each finding so you can check the evidence yourself.

## Privacy

Monitoring an agent creates a sensitive record of its own. **Flowveil keeps its records on your computer.**

- Collection and analysis run locally without an account, cloud service, or AI tokens.
- The collectors leave out chat history, file contents, and network payloads.
- Reports open offline in your browser. They contain file paths, process names, and network addresses, so review them before sharing.

## Platform support

Flowveil is in early development. What you can verify depends on how the session was captured.

| Platform | What you can see | Limits |
| --- | --- | --- |
| **macOS** | Live charts of open files, processes, and connected peers | Snapshots can miss brief activity and cannot confirm reads or transfers. |
| **Linux x86_64** | A timeline of process activity, file reads, and network sends with byte counts | Experimental recording covers selected system calls for a command you launch and its descendants. |

## Help shape Flowveil

Which decisions about agent access are still hard to make? [Tell us what you want to verify](https://github.com/Flowveil/.github/issues/new). Please keep raw reports and private paths out of public issues.

Built in Rust · [Apache License 2.0](https://github.com/Flowveil/.github/blob/main/LICENSE)
