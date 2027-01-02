<h1 align="center">DSH Conversation Navigator</h1>

<p align="center">
  <strong>Find an earlier decision in DeepSeek Harness Web and jump back to the latest turn.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/DSH%20Web-505eca" alt="DSH Web" />
  <img src="https://img.shields.io/badge/pnpm-a76b09" alt="pnpm" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/MITNC--1.0-555" alt="MITNC-1.0" /></a>
</p>

<p align="center">
  <strong>English</strong> · <a href="README.zh-CN.md">Simplified Chinese</a>
</p>

<p align="center">
  <a href="#find-a-decision">Find a decision</a> · <a href="#four-viewing-modes">Four viewing modes</a> · <a href="#install">Install</a> · <a href="#faq">FAQ</a> · <a href="GUIDE.md">Guide</a>
</p>

![Example search for an earlier export decision](docs/navigation-en.svg)

## Find a decision

Suppose a long conversation contains dozens of command logs and you want to recover an earlier decision about the export format.

1. Open search at the top left and type “export”. Matches come from your prompts and assistant replies. Command output, tool calls and reasoning are skipped.
2. Hover over a match to see the full question. Click to jump to the original text or use the arrow to reveal replies, commands and tool steps for that turn.
3. As you scroll, the highlight follows your reading position. Jump back to the latest turn to continue the conversation.

The panel reads the message order from the active DSH session and rebuilds the outline when you switch sessions or workspaces. Load one earlier page at a time or fetch the entire history on demand.

## Four viewing modes

- **Grouped turns** keep one question per row. Expand a turn for details and collapse all rows when you finish.
- **Flat view** gives each step its own row. Colored markers distinguish questions, replies, tools and compression events.
- **Minimal right** leaves a slim position indicator at the edge. Hover to reveal the outline.
- **Minimal left** frees the right edge for other panels.

Drag the header in either full view to move the panel. The browser remembers its position, docking state and preferred side. Search terms and expanded rows last only for the current page.

## Install

Make sure `pnpm` is on your PATH, then install this fork into the web profile.

```sh
dsh plugin --profile web add github:KeS1Ke/dsh-conversation-navigator
```

Restart `dsh web` and open the navigator from a conversation header. Try jumping to the first turn and then back to the latest one.

## FAQ

<details>
<summary><strong>Why is a familiar keyword missing?</strong></summary>

Load earlier messages first. If the word appeared only in command output, search for the original prompt and expand its tool steps.

</details>

<details>
<summary><strong>Why does search work but jumping fails after a DSH update?</strong></summary>

Navigation relies on message anchors in the chat view. Check the [compatibility notes](GUIDE.md) for the selectors used by this version.

</details>

---

[User guide](GUIDE.md) · [Upstream project](https://github.com/gjj-star/dsh-conversation-navigator) · [License](LICENSE)
