<p align="center"><img src="media/icon-180.png" width="96" alt="Savor icon"></p>

<h1 align="center">Savor</h1>

<p align="center"><b>Run a dozen conversations. Know which one needs you.</b><br>
Savor runs many Claude Code conversations on your own computer, free, and puts the ones waiting on you at the top.</p>

<p align="center"><a href="https://github.com/IlyaBSR/savor-releases/releases/latest/download/Savor-arm64.dmg">Download for Apple silicon</a> · <a href="https://github.com/IlyaBSR/savor-releases/releases/latest/download/Savor-x64.dmg">Intel</a> · <a href="https://savor-app.dev">savor-app.dev</a> · <a href="https://ko-fi.com/savorapp">Support on Ko-fi</a></p>

![Savor: the conversation list beside a chat, files and a terminal](media/overview.png)

## What it does

**One list. Every conversation. Its state, at a glance.** Open all workspaces together and split the window into panes, each from a different workspace.

![Several workspaces side by side](media/demo-workspaces.gif)

**Chat, files, changes and a terminal. In one window.** Approvals and questions appear in the conversation, files open beside it, and the diff and a shell are a click away.

![A file opening beside the conversation](media/demo-document.gif)

**Conversations that start others.** One conversation starts others for side tasks, each on its own model, and they report back when they finish.

![A conversation starting child conversations](media/demo-children.gif)

**Answer from your phone.** Approvals, questions and replies work on your phone too, while Savor keeps running on your Mac.

<p align="center"><img src="media/phone-list.png" width="300" alt="Savor's conversation list on a phone"></p>

**Your files stay on your computer.** Savor has no account and no AI API of its own; it runs the tools you already have.

## Download

- **Apple silicon (M1 and later):** [Savor-arm64.dmg](https://github.com/IlyaBSR/savor-releases/releases/latest/download/Savor-arm64.dmg)
- **Intel:** [Savor-x64.dmg](https://github.com/IlyaBSR/savor-releases/releases/latest/download/Savor-x64.dmg)

Older versions: [all releases](https://github.com/IlyaBSR/savor-releases/releases). Use the DMG files; the "Source code" links hold only this README.

## Requirements

- macOS 13 Ventura or later
- The `claude` command-line tool, signed in

## Install

1. If you don't have Claude Code yet, install it and sign in: run `claude` once in Terminal.
2. Download the DMG for your Mac (above) and open it.
3. Drag **Savor** into **Applications**.
4. Open Savor from Applications.
5. Pick a folder to work in: a repo, or wherever you usually open Claude Code. New conversations start there.

Savor updates itself after that.

## Problems or ideas

Open an [issue](https://github.com/IlyaBSR/savor-releases/issues).
