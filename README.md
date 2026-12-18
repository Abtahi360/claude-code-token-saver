<div align="center">

# 🧠 Claude Code Token Saver

### Opus plans. Sonnet codes. Haiku explores.
**Stretch your Claude Code limits by giving each model the job it does best.**

![Claude Code](https://img.shields.io/badge/Claude%20Code-Workflow-D97757?style=for-the-badge&logo=anthropic&logoColor=white)
![Token Optimization](https://img.shields.io/badge/Token-Optimization-success?style=for-the-badge)
![Models](https://img.shields.io/badge/Models-Opus%20%7C%20Sonnet%20%7C%20Haiku-blueviolet?style=for-the-badge)
![OS](https://img.shields.io/badge/OS-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey?style=for-the-badge)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)
![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-brightgreen?style=for-the-badge)

</div>

---

## 📑 Table of Contents

- [✨ Why This Works](#-why-this-works)
- [🧭 Architecture](#-architecture)
- [📊 Model Roles](#-model-roles)
- [📋 Prerequisites](#-prerequisites)
- [⚡ Step 1: Enable Opus Plan Mode](#-step-1-enable-opus-plan-mode)
- [🤖 Step 2: Create the Global Haiku Subagent](#-step-2-create-the-global-haiku-subagent)
- [💡 Pro Tip: LS Is Optional](#-pro-tip-ls-is-optional)
- [🔄 Step 3: Restart and Verify](#-step-3-restart-and-verify)
- [🔀 Switch from Auto to Plan](#-switch-from-auto-to-plan)
- [💻 Platform Guide](#-platform-guide)
- [🔧 Troubleshooting and FAQ](#-troubleshooting-and-faq)
- [🤝 Contributing and License](#-contributing-and-license)

---

## ✨ Why This Works

Not every part of a coding task needs your most expensive model. This setup splits the work three ways:

- 🏛️ **Opus** designs the approach (the *thinking*).
- 🛠️ **Sonnet** writes the code (the *doing*).
- 🔍 **Haiku** searches your local files and folders (the *fetching*).

Because the cheapest model handles the high-volume file exploration and the strongest model only plans, you spend far fewer tokens per complex task. You set it up **once**, and it applies to **every project and future session**.

---

## 🧭 Architecture

```mermaid
flowchart TD
    A["📝 User Prompt<br/>(Plan Mode)"] --> B["🔍 Haiku<br/>codebase-explorer subagent<br/>finds files, paths, context"]
    B --> C["🏛️ Opus<br/>Architecture and Plan"]
    C --> D{"✅ User Approval"}
    D -- "Approved" --> E["🛠️ Sonnet<br/>Code Execution"]
    D -- "Revise" --> C
```

---

## 📊 Model Roles

| Model | Role | Trigger | Token Impact |
|-------|------|---------|--------------|
| 🏛️ **Opus** | Architecture and planning | Automatically, only while in **Plan** mode | Spent only on the plan, not on every edit |
| 🛠️ **Sonnet** | Writing and executing code | Default outside Plan mode, and after plan approval | Handles the bulk of implementation work |
| 🔍 **Haiku** | Fast local file exploration (`codebase-explorer`) | Auto-delegated for broad searches, dependency tracing, and structure analysis | Cheapest model absorbs the heavy file-reading |

---

## 📋 Prerequisites

- Claude Code installed, as one of: **VS Code extension**, **Antigravity**, or the **CLI**
- A project folder (or your home folder) open in Claude Code
- A plan that includes access to Opus, Sonnet, and Haiku

---

## ⚡ Step 1: Enable Opus Plan Mode

In the Claude Code chat input, run:

```text
/model opusplan
```

**Expected confirmation:**

```text
Set model to Opus in plan mode, else Sonnet and saved as your default for sessions
```

✅ This is saved as your default, so you only do it once.

---

## 🤖 Step 2: Create the Global Haiku Subagent

In the **same chat**, paste the prompt below. Claude will create the subagent file and add the auto-delegation rule for you.

> 📍 **Paths:** use `~/.claude/` on macOS/Linux and `C:\Users\<YourUsername>\.claude\` on Windows. Claude resolves `~` for you.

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

**What you should end up with:**

| File | Purpose |
|------|---------|
| `~/.claude/agents/codebase-explorer.md` | The Haiku-powered exploration subagent |
| `~/.claude/CLAUDE.md` | Global rule: delegate broad searches to `codebase-explorer` first |

---

## 💡 Pro Tip: LS Is Optional

In current Claude Code versions, **`Glob`** already handles file listing. Claude may point out that it has no tool named `LS`. You can safely shorten the tools line to:

```yaml
tools: Read, Glob, Grep
```

Keeping `LS` is harmless, so either version works.

---

## 🔄 Step 3: Restart and Verify

> ⚠️ **The subagent loads only at session start.** The session that created the file started before it existed, so calling the agent there can return *"not found"*. This is expected.

1. **Start a new session**, or close and reopen your editor / reload the window.
2. Look at the model selector. You should see **`Opus Plan Mode High`**.
3. Optionally, ask Claude to list its available agents and confirm `codebase-explorer` appears.

✅ If you see `Opus Plan Mode High`, setup is complete.

---

## 🔀 Switch from Auto to Plan

> 🚨 **This step is essential.** The execution mode selector must be set to **`Plan`**, not **`Auto`**, for complex tasks.

| Mode | What happens |
|------|--------------|
| **`Plan`** ✅ | Opus plans, Haiku explores, Sonnet executes after your approval |
| **`Auto`** ⚠️ | **Opus is skipped.** Only Sonnet + Haiku are used |

**How to switch:**
- Press **`Shift + Tab`** to cycle modes, **or**
- Click the mode toggle next to the input box (it shows `Plan` when active)

---

## 💻 Platform Guide

The commands and prompts are identical everywhere. Only the entry point and file paths differ.

### 🟦 VS Code (Claude Code extension)
1. Open your project folder and open the Claude Code chat panel.
2. Run `/model opusplan`, then paste the Step 2 prompt.
3. Reload the window (`Ctrl/Cmd + Shift + P` → **Developer: Reload Window**) or fully restart VS Code.
4. Confirm `Opus Plan Mode High` in the selector and set the mode to **Plan**.

### 🚀 Antigravity
1. Open Claude Code in the same way as in VS Code, with the chat input in the Claude Code panel.
2. Run `/model opusplan`, then paste the Step 2 prompt.
3. Fully restart Antigravity so the subagent loads.
4. Confirm the model selector and switch the mode to **Plan**.

### ⌨️ Claude Code CLI

```bash
cd your-project
claude
```

Then run `/model opusplan`, paste the Step 2 prompt, **exit and start a new `claude` session**, and press `Shift + Tab` to reach **Plan** mode.

### 🗂️ OS Path Notes

| OS | Global agent file location |
|----|----------------------------|
| 🪟 Windows | `C:\Users\<YourUsername>\.claude\agents\codebase-explorer.md` |
| 🍎 macOS | `~/.claude/agents/codebase-explorer.md` |
| 🐧 Linux | `~/.claude/agents/codebase-explorer.md` |

---

## 🔧 Troubleshooting and FAQ

<details>
<summary><b>The subagent returns "not found" right after creation.</b></summary>

The current session started before the file existed. Start a new session or reload the window, and it will load.
</details>

<details>
<summary><b>How do I verify the subagent is loaded?</b></summary>

Open a fresh session and ask Claude to list its loaded agents. `codebase-explorer` should appear. Note that being loaded is not the same as having run on Haiku: after giving Claude a real exploration task, check which model the subagent used.
</details>

<details>
<summary><b>I don't see "Opus Plan Mode High" in the selector.</b></summary>

Re-run `/model opusplan`, confirm you get the *"Set model to Opus in plan mode, else Sonnet…"* message, then restart the session.
</details>

<details>
<summary><b>How do I edit an Opus plan without leaving Plan Mode?</b></summary>

Reply with your requested changes while still in Plan mode. Opus will revise the plan. Approve it only when you're happy, and Sonnet then executes.
</details>

<details>
<summary><b>Does Opus still run if I'm on Auto?</b></summary>

No. In `Auto`, only Sonnet and Haiku are used. Switch to `Plan` for complex work.
</details>

<details>
<summary><b>When should I stick with Auto / Sonnet?</b></summary>

For tiny fixes such as a typo, a one-line change, or a rename, planning with Opus is overkill. Stay in `Auto` and save the Opus planning pass for multi-file or architectural tasks.
</details>

<details>
<summary><b>Claude says it has no tool named <code>LS</code>.</b></summary>

See the [Pro Tip](#-pro-tip-ls-is-optional). `Glob` covers file listing, so you can remove `LS` from the `tools` line.
</details>

---

## 🤝 Contributing and License

Contributions are welcome! Found a clearer step, a platform quirk, or a better subagent prompt?

1. 🍴 Fork the repo
2. 🌿 Create a branch (`git checkout -b improve-guide`)
3. 💬 Commit your changes
4. 📬 Open a Pull Request

**📄 License:** Released under the [MIT License](LICENSE).

---

<div align="center">

### ⭐ Did this save your tokens?
**Give the repo a star so other developers can find it!**

Made for developers who want more done per rate limit. 🚀

</div>
