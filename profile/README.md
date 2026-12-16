# What did your AI agent do on your computer?

You asked an agent to edit a README. It changed three lines. **What else happened while it worked?**

Flowveil helps you inspect the activity behind a task. Follow an agent and the processes it starts, see which files appear in the session, and review network activity alongside them. It works at the operating system level, so you can use it across agents without a vendor integration.

## Reading the evidence

Imagine you marked a folder as private before starting the task. Here’s how to interpret three possible observations.

| What Flowveil observed | What you can conclude |
| --- | --- |
| A helper had a private file open. | The file was open at the time of the snapshot. Whether the helper read it is unknown. |
| The helper read 64 bytes from the file. | The read succeeded. You can check whether it made sense for the task. |
| The same helper sent 512 bytes a second later. | The timing is worth reviewing. The contents of the transmission are unknown. |

## Platform support in the early preview

- **macOS** — Follow a running process and its children in a local dashboard. Charts show open files, connected peers, and processes over time. Sampling can miss brief activity.
- **Linux x86_64** — Launch a command under the experimental recorder to see successful reads and network byte counts in an offline report.

You can exclude routine file activity before saving a report. Collection and analysis run locally, with no account, cloud service, or model calls required.

Flowveil is built in Rust and licensed under the [Apache License 2.0](https://github.com/Flowveil/.github/blob/main/LICENSE).
