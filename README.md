# DSH Conversation Navigator

**English** · [Simplified Chinese](README.zh-CN.md)

Navigate long conversations in DeepSeek Harness Web. Search prompts and replies, jump to a turn, and follow your current position as you scroll.

## Find an earlier decision

1. Open search in the top-left corner and enter a keyword. Search covers your questions and assistant replies, skipping tool calls and command output.
2. Hover to read a full question, then select a match to jump to the original message. Expand the arrow to inspect replies and tool steps for that turn.
3. If the conversation is only partly loaded, load an earlier page or the full history. Jump back to the latest turn when you finish.

## Four ways to browse

| Mode | Use it to |
| --- | --- |
| Full | Review a conversation grouped by question. |
| Hidden | Scan individual steps with color-coded badges. |
| Minimal right | Keep only position markers visible until you hover. |
| Minimal left | Leave the right side free for another panel. |

Drag the header in full or hidden mode to move the panel. The position and preferred side for minimal mode survive a reload.

## Install

Make sure `pnpm` is on your PATH, then install this fork.

```sh
dsh plugin --profile web add github:KeS1Ke/dsh-conversation-navigator
```

Restart `dsh web` and open the navigator from the conversation header. Expand a turn to inspect its steps or switch to minimal mode.

[User guide](GUIDE.md) · [Upstream project](https://github.com/gjj-star/dsh-conversation-navigator) · [License](LICENSE)
