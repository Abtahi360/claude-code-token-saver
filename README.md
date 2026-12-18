<div align="center">

# 🧠 Claude Code Token Saver

**Opus plans. Sonnet codes. Haiku explores.**

![Claude Code](https://img.shields.io/badge/Claude%20Code-Workflow-D97757?style=for-the-badge&logo=anthropic&logoColor=white)
![Token Optimization](https://img.shields.io/badge/Token-Optimization-success?style=for-the-badge)
![Models](https://img.shields.io/badge/Models-Opus%20%7C%20Sonnet%20%7C%20Haiku-blueviolet?style=for-the-badge)
![OS](https://img.shields.io/badge/OS-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey?style=for-the-badge)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)
![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-brightgreen?style=for-the-badge)

</div>

Give each model the job it does best, and stretch your Claude Code limits. Two commands, set up once, works in every project.

## 📊 Model roles

| Model | Role | Trigger | Token impact |
|-------|------|---------|--------------|
| 🏛️ **Opus** | Architecture and planning | Plan mode only | Spent on the plan, not every edit |
| 🛠️ **Sonnet** | Writes and runs code | Default, and after plan approval | Does the bulk of the work |
| 🔍 **Haiku** | Local file exploration | Auto-delegated for searches | Cheapest model reads the files |

## ⚡ Step 1: Enable Opus Plan

In the Claude Code chat input, run:

```text
/model opusplan
```

Expected output:

<img width="1322" height="97" alt="step1-output" src="https://github.com/user-attachments/assets/14f1280a-9d0b-4eba-aa9a-e3ce41a127d0" />

It is saved as your default, so you only do this once.

## 🤖 Step 2: Create the Haiku subagent

In the same chat, paste this prompt. Claude creates the subagent file and the auto-delegation rule for you.

```text
Please set up a permanent, global custom subagent named `codebase-explorer` in my user home directory (`~/.claude/agents/codebase-explorer.md`, resolving `~` to my actual user profile path) so that it automatically applies across all my projects and future Claude Code sessions.

1. Create the directory `~/.claude/agents/` if it does not already exist.

2. Create `~/.claude/agents/codebase-explorer.md` with the following exact content:

---
name: codebase-explorer
description: Fast codebase search, file discovery, log reading, and structure analysis. Use proactively whenever you need to locate files, trace dependencies, or gather context before editing.
tools: Read, Glob, Grep, LS
model: haiku
---
You are a fast, token-efficient codebase exploration specialist.
Your job is to search files, read code, and return ONLY a concise, structured summary of the exact file paths, relevant function names, and line numbers needed. Do not paste entire files unless explicitly asked.

3. Also check my global `~/.claude/CLAUDE.md` (create it if it doesn't exist) and append a brief instruction telling yourself to always delegate broad file searches, codebase exploration, and dependency tracing to the `codebase-explorer` subagent first to conserve tokens.

4. Once done, confirm the exact file paths created/updated and verify that the subagent is active globally.
```

Expected result:

<img width="1329" height="251" alt="step2-output" src="https://github.com/user-attachments/assets/0efe3dbd-2707-40cf-ada8-9bded23792f1" />

| OS | Files created |
|----|---------------|
| 🪟 Windows | `C:\Users\<YourUsername>\.claude\agents\codebase-explorer.md` and `...\.claude\CLAUDE.md` |
| 🍎 macOS / 🐧 Linux | `~/.claude/agents/codebase-explorer.md` and `~/.claude/CLAUDE.md` |

## 🔄 Step 3: Restart and verify

The subagent loads only at session start. Start a new session or reload your editor window, then look for **`Opus Plan Mode High`** in the model selector.

<img width="1531" height="737" alt="final-check" src="https://github.com/user-attachments/assets/7e1cca52-21cd-4e7a-b691-102114522a93" />

## 🔀 Use Plan mode, not Auto

Switch the mode selector from **Auto** to **Plan** for complex tasks (`Shift + Tab` or click the toggle).

| Mode | Result |
|------|--------|
| **Plan** ✅ | Opus plans, Haiku explores, Sonnet executes |
| **Auto** ⚠️ | Opus is skipped. Only Sonnet and Haiku run |

## 💻 Platforms

The commands are identical everywhere. Only the restart step differs.

| Platform | Restart step |
|----------|--------------|
| 🟦 **VS Code** | `Ctrl/Cmd + Shift + P` → **Developer: Reload Window** |
| 🚀 **Antigravity** | Fully restart the app |
| ⌨️ **CLI** | Exit and run `claude` again |

Works on Windows, macOS and Linux.

## 🔧 Troubleshooting

<details>
<summary><b>Subagent returns "not found"</b></summary>

The session started before the file existed. Start a new session or reload the window.
</details>

<details>
<summary><b>How do I check it's loaded?</b></summary>

In a fresh session, ask Claude to list its loaded agents. `codebase-explorer` should appear.
</details>

<details>
<summary><b>I don't see "Opus Plan Mode High"</b></summary>

Re-run `/model opusplan`, confirm the output shown in Step 1, then restart.
</details>

<details>
<summary><b>How do I edit a plan without leaving Plan mode?</b></summary>

Reply with your changes while still in Plan mode. Opus revises the plan. Approve when ready.
</details>

<details>
<summary><b>When should I use Auto / Sonnet?</b></summary>

For tiny fixes like a typo or a rename. Save Plan mode for multi-file or architectural work.
</details>

## 🤝 Contributing

PRs are welcome. Fork, branch, commit, and open a pull request.

<div align="center">

### ⭐ Did this save your tokens? Star the repo!

</div>
