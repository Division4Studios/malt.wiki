<p align="center"><img src="images/hero.png" alt="MALT: review every block as it lands" width="960"></p>

**MALT (Multi-Agent Local Team)** is a VS Code extension that reviews AI-assisted code **one changed block at a time, as it lands**, against your project's own standards, with a sandboxed local Claude reviewer. Good changes merge faster; slop never reaches the pull request.

> The documentation lives in the repository, so it's reviewed and versioned with the code. This wiki is the map.

## Start here

| | |
|---|---|
| 🚀 [Getting started](https://github.com/Division4Studios/multi-agent-local-team/blob/dev/docs/getting-started.md) | Install, start the reviewer, review your first change |
| ⚙️ [Settings and commands](https://github.com/Division4Studios/multi-agent-local-team/blob/dev/docs/configuration.md) | Every setting, model and effort per review type |
| 📏 [Standards](https://github.com/Division4Studios/multi-agent-local-team/blob/dev/docs/standards.md) | How MALT reads your docs and configs and turns them into rules |
| 🩺 [Troubleshooting](https://github.com/Division4Studios/multi-agent-local-team/blob/dev/docs/troubleshooting.md) | Known limitations and fixes |

## How it works

<p align="center"><img src="images/pipeline.png" alt="How MALT reviews a change" width="960"></p>

Read more in the [architecture guide](https://github.com/Division4Studios/multi-agent-local-team/blob/dev/docs/architecture.md).

## Why you can trust the reviewer

<p align="center"><img src="images/trust.png" alt="The trust boundary between repository text and the reviewer" width="960"></p>

Code under review can try to talk to the reviewer. MALT keeps repository text out of its instructions and checks every answer. See [SECURITY.md](https://github.com/Division4Studios/multi-agent-local-team/blob/dev/SECURITY.md).

## Get involved

- 💬 [Discord](https://discord.gg/DwSpsGjvFY): chat, help, ideas, development and office hours
- ❓ [Discussions → Q&A](https://github.com/Division4Studios/multi-agent-local-team/discussions/categories/q-a): questions with searchable answers
- 🐛 [Issues](https://github.com/Division4Studios/multi-agent-local-team/issues/new/choose): bugs, wrong verdicts, features, rule proposals
- 🗺️ [Roadmap](https://github.com/users/Division4Studios/projects/12)
- 🤝 [Contributing](https://github.com/Division4Studios/multi-agent-local-team/blob/dev/CONTRIBUTING.md), including how to [sign your commits](https://github.com/Division4Studios/multi-agent-local-team/blob/dev/CONTRIBUTING.md#signing-your-commits)
