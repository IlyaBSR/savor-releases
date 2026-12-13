<p align="center"><img src="media/icon-180.png" width="96" alt="Savor icon"></p>

<h1 align="center">Savor</h1>

<p align="center"><b>Run a dozen conversations. Know which one needs you.</b><br>
A free Mac app that runs many Claude sessions side by side and puts the ones waiting on you at the top.</p>

<p align="center"><a href="https://github.com/IlyaBSR/savor-releases/releases/latest/download/Savor-arm64.dmg">Download for Apple silicon</a> · <a href="https://github.com/IlyaBSR/savor-releases/releases/latest/download/Savor-x64.dmg">Intel</a> · <a href="https://savor-app.dev">savor-app.dev</a><br>
<sub>macOS 13 or later · needs Claude Code installed and signed in</sub></p>

<p align="center"><a href="https://ko-fi.com/savorapp"><img src="https://img.shields.io/badge/Ko--fi-Support%20Savor-FF5E5B?logo=kofi&logoColor=white" alt="Support Savor on Ko-fi" height="28"></a></p>

![Savor: the conversation list beside a chat, files and a terminal](media/overview.png)

## What Savor is

Claude Code is Anthropic's coding assistant: you run `claude` in a terminal and it reads, edits and runs code in your project. With one session that's all you need. With five, you're hunting through terminal tabs for the one that has waited twenty minutes on a permission prompt.

Savor is a window for running many of them at once. Each conversation is its own `claude` process on your Mac, using the login you already have. Savor shows which ones are working, which are done and which need you, and you answer from the list or from your phone.

- **Free.** Savor costs nothing. You keep paying for Claude as you do now (subscription or API); Savor adds no second bill.
- **Local.** No account, no Savor server, no AI API of its own. Your code and conversations stay on your Mac.
- **Independent.** Savor runs Claude Code; it isn't made or endorsed by Anthropic.

## Why not just…

- **…the `claude` CLI in a few terminals (or tmux)?** That works until you have to remember which pane is waiting. Savor tracks it for you, shows approvals and questions as cards you answer in place, and can put each task on its own git branch so parallel work doesn't collide.
- **…Claude's own desktop or web app?** Use those if one conversation at a time suits you, or you want sessions running in Anthropic's cloud. Savor is for many local sessions at once, mixed with other models, on your own machine.
- **…an AI editor?** Editors are built around the file you're editing. Savor is built around the conversations: what each one is doing and what it's waiting for. Keep your editor; Savor runs next to it.

## What it does

**One list. Every conversation. Its state, at a glance.** Open all your workspaces together and split the window into panes, each from a different workspace.

![Several workspaces side by side](media/demo-workspaces.gif)

**Answer from your phone.** Approvals, questions and replies work on your phone too, with a notification when something needs you, while Savor keeps running on your Mac.

<p align="center"><img src="media/phone-list.png" width="300" alt="Savor's conversation list on a phone"></p>

**Reach your home Mac from anywhere.** With [Tailscale](https://tailscale.com) on your Mac and phone, Savor opens on your phone over a private, encrypted connection, with no ports opened on your router. Claude, running on the Mac, can then work with things on your home network, like Home Assistant or a NAS.

![How Savor reaches your home from your phone, over Tailscale](media/tailscale-architecture.svg)

**Keep it private with a local model.** If [Ollama](https://ollama.com) is installed on your Mac, Savor finds it and lists its models next to Claude. Pick one, and the conversation runs on your Mac: no AI company sees your prompts, files or replies. (One exception: codebase search asks Claude Haiku to rank results while you have Claude usage left; turn codebase search off for a workspace to keep everything local.)

![Private mode: your prompts stay on your Mac, with Ollama](media/private-mode-ollama.svg)

**Conversations that start others.** One conversation hands side tasks to child conversations, each on its own model, and they report back when they finish. A child can run on a local model through Ollama, which keeps working after you've hit your Claude usage limit.

![A conversation starting child conversations](media/demo-children.gif)

**Chat, files, changes and a terminal in one window.** Files open beside the conversation and follow Claude's edits; the diff, commits and a shell are a click away.

![A file opening beside the conversation](media/demo-document.gif)

**See what fills the context.** A thin colored line above the composer shows what's using the conversation's context: hover a color for its tokens, click for the full breakdown. Images can be saved as files with a short description, so they stop costing tokens on every message.

<details>
<summary><b>Also built in</b></summary>

- **Schedules:** prompts that run on a timer, each in a new conversation.
- **Pull requests:** list a repo's open PRs and check one out on its own branch. A PR from a fork runs without that repo's hooks.
- **Auto-fix:** Savor watches a PR's checks and review comments and hands new failures to Claude to fix.
- **Code search:** Claude finds the code a question is about, not only exact text.
- **Charts and diagrams:** Claude can answer with interactive charts, diagrams, checklists and tables.
- **Usage at a glance:** your plan's limit in the sidebar, and "Continue when it resets" when a limit stops Claude.

</details>

## Is it safe?

- Savor listens only on your Mac unless you turn on access from other devices, and every request needs a secret token (or a password you set).
- It never reads or copies your Claude credentials; sign-in stays in Claude Code's own flow.
- Claude asks before editing files or running commands unless you pick a more permissive mode, as in the terminal.

## Who it's not for

If you run one Claude Code session at a time and like the terminal, keep doing that. Savor pays off once you have several going.

## Install

1. Install Claude Code and sign in: run `claude` once in Terminal.
2. Download the DMG for your Mac: [Apple silicon (M1 and later)](https://github.com/IlyaBSR/savor-releases/releases/latest/download/Savor-arm64.dmg) or [Intel](https://github.com/IlyaBSR/savor-releases/releases/latest/download/Savor-x64.dmg).
3. Open it, drag **Savor** into **Applications**, then open Savor.
4. Pick a folder to work in: a repo, or wherever you usually run `claude`.

Savor updates itself after that. Older versions are on the [releases page](https://github.com/IlyaBSR/savor-releases/releases). Use the DMG files; the "Source code" links hold only this README.

## Problems or ideas

Open an [issue](https://github.com/IlyaBSR/savor-releases/issues).

## License

All rights reserved. Savor is free to download and use under its [terms of use](https://savor-app.dev/terms) and [privacy policy](https://savor-app.dev/privacy).

## Support Savor

Savor is free and made by one person. If it saves you time, a tip on Ko-fi keeps it going.

<p><a href="https://ko-fi.com/savorapp"><img src="https://img.shields.io/badge/Ko--fi-Support%20Savor-FF5E5B?logo=kofi&logoColor=white" alt="Support Savor on Ko-fi" height="28"></a></p>
