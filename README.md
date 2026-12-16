<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github.com/user-attachments/assets/b879b4bb-88dc-4980-b604-e91f3677cfc4">
    <img src="assets/banner.png" alt="Grounded Copy. The printer isn’t broken, it needs paper, with “isn’t broken, it” struck out. Help AI say clearly and get to the point." width="960">
  </picture>
</p>

<p align="center">
  <strong>Output rules and a copy checker for AI agents.</strong>
</p>

<p align="center">
  <a href="https://github.com/HiroHyun/grounded-copy/actions/workflows/copy-lint.yml"><img src="https://github.com/HiroHyun/grounded-copy/actions/workflows/copy-lint.yml/badge.svg" alt="Self-test status"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-AGPL--3.0--only-2ea44f.svg" alt="AGPL-3.0-only License"></a>
  <a href="https://www.skills.sh/hirohyun/grounded-copy"><img src="https://www.skills.sh/b/hirohyun/grounded-copy" alt="Skills CLI installs"></a>
</p>

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.zh.md">简体中文</a>
</p>

<p align="center">
  <a href="https://hirohyun.github.io/groundedcopy/">Product website</a> ·
  <a href="https://github.com/HiroHyun/groundedcopy">Website source</a>
</p>

<p align="center">
  <a href="#try-it">Try it</a> ·
  <a href="#install">Install</a> ·
  <a href="#choose-a-writing-mode">Choose a writing mode</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#before-and-after">Before and after</a> ·
  <a href="#more-help">More help</a>
</p>

# grounded-copy

Your agent cuts the half of a sentence that sets the fact against something nobody said. "The file isn't missing, it's empty." becomes "The file is empty."

`grounded-copy` works on chat replies and on the documents your agent writes. A separate mode covers product pages and marketing copy.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github.com/user-attachments/assets/31ba417f-c204-4217-9ed7-5b0faa5e1cca">
    <img src="https://github.com/user-attachments/assets/0dfe252d-d725-4343-a909-b6b2846f1f35" alt="Bar chart: 14% of answers hold a phrase Grounded Copy targets with the plugin and 64% without it, and people’s answers sit at 20%." width="880">
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github.com/user-attachments/assets/26b41acc-313e-4621-853e-f81ec13a2027">
    <img src="https://github.com/user-attachments/assets/c658b186-8642-4470-8d22-b5f9f6b20adb" alt="Table chart: an answer written with Grounded Copy takes 36% fewer tokens and 40% less time than one written and then rewritten with the humanizer skill." width="880">
  </picture>
</p>

| Per answer | No plugin | Grounded Copy | Write, then humanizer |
|---|---:|---:|---:|
| **All 300 questions** | | | |
| Answers with a targeted phrase | 64% | 14% | |
| Words | 273.8 | 276.3 | |
| Tokens | 22,871 | 23,084 | |
| **100 of the questions** | | | |
| Answers with a targeted phrase | 68% | 18% | 45% |
| Answers with a long dash | 71% | 37% | 1% |
| Words | 280.1 | 283.8 | 287.0 |
| Tokens | 22,441 | 23,501 | 36,957 |
| Seconds | 47.3 | 42.9 | 71.7 |

Measured in October 2026 with grounded-copy 0.7.0 and gpt-6.1-sol in Codex, on 300 questions from five Stack Exchange sites, with phrases counted by the plugin's own checker. A targeted phrase is one the plugin's rules cut, such as "rather than"; 20% of people's answers to the same questions hold one. Seconds are medians. Tokens are what Codex logged for the whole request, which holds far more than the answer. The [results page](https://hirohyun.github.io/groundedcopy/#results) has the full record to download.

## Try it

The plugins for Claude Code, Codex, Antigravity, Gemini CLI, and dsh load the rules for your saved mode in every session, with no instruction from you. The mode is `chat` until you change it. Start a session and ask your question. In Codex, approve the plugin's hooks the first time the app asks.

With the skill alone, name it in your request, such as "Use grounded-copy to answer."

In a chat app with no plugin support, paste the rules into its custom instructions. [Setup](skills/grounded-copy/references/setup.md#chat-apps) says which parts to copy.

For product pages or marketing copy, switch to `copy` mode first.

## Install

For Antigravity, Gemini CLI, or dsh, go to [Install for one agent](#install-for-one-agent).

For Claude Code and Codex, one command adds the plugin to each one it finds. It also installs the skill for your other agents through the Skills CLI. It needs Python 3, and the skill also needs Node.js with `npx`. The command starts at once and asks no question first. To see its steps before they run, [preview them from a clone](skills/grounded-copy/references/setup.md#install-from-a-clone).

**macOS, Linux, WSL, or Git Bash:**

```bash
curl -fsSL https://raw.githubusercontent.com/HiroHyun/grounded-copy/main/install.sh | sh
```

**Windows PowerShell:**

```powershell
irm https://raw.githubusercontent.com/HiroHyun/grounded-copy/main/install.ps1 | iex
```

### Install for one agent

The hooks in Claude Code, Codex, Antigravity, and Gemini CLI need Python 3. Without it they do nothing and show no error.

Where a row says "from a clone", run this first:

```bash
git clone https://github.com/HiroHyun/grounded-copy
cd grounded-copy
```

| Install for | Commands |
|---|---|
| Claude Code | `claude plugin marketplace add HiroHyun/grounded-copy`<br>`claude plugin install grounded-copy@hirohyun-plugins -s user` |
| Codex | `codex plugin marketplace add HiroHyun/grounded-copy`<br>`codex plugin add grounded-copy@hirohyun-plugins` |
| Antigravity | From a clone: `agy plugin install ./dist/antigravity/grounded-copy` (or copy the folder into `~/.gemini/config/plugins/grounded-copy`) |
| Gemini CLI | From a clone: `gemini extensions install ./dist/gemini/grounded-copy` |
| DeepSeek Harness (dsh) in a terminal | `dsh plugin --profile <profile> add github:HiroHyun/grounded-copy` |
| Agents supported by the Skills CLI | `npx skills add HiroHyun/grounded-copy --skill grounded-copy -g --yes` |

For `<profile>`, use the profile you start dsh with, such as `web`, then restart dsh. In the dsh desktop app, open Plugins, choose Add plugin, and enter the npm package [`dsh-grounded-copy`](https://www.npmjs.com/package/dsh-grounded-copy).

> [!TIP]
> The plugins apply the rules in every chat and save your writing mode. A skill on its own loads when the agent judges it relevant.
>
> See [setup](skills/grounded-copy/references/setup.md) for installation checks, updates, Windows help, and removal.

## Choose a writing mode

Your choice stays saved after a restart. The commands and messages call a mode a profile.

| Mode | Use it for |
|---|---|
| `chat` (default) | Everyday interaction and ordinary document processing. |
| `copy` | Product pages, marketing copy, and similar text. |
| `off` | Work that needs the original wording or a different writing style. |

**Claude Code:**

```text
/grounded-copy:grounded chat
/grounded-copy:grounded copy
/grounded-copy:grounded off
```

Use `/grounded-copy:grounded` to see the current mode.

**Codex:**

```text
$grounded-profile chat
$grounded-profile copy
$grounded-profile off
$grounded-profile status
```

**Gemini CLI and dsh:**

```text
/grounded chat
/grounded copy
/grounded off
```

Use `/grounded` to see the current mode.

**Antigravity:**

Ask the agent to run `grounded-profile` with `chat`, `copy`, `off`, or `status`.

> [!IMPORTANT]
> **For a faithful translation, set `off` first.** The rules can otherwise prompt the agent to remove a comparison that belongs to the original text.

## How it works

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github.com/user-attachments/assets/2494c433-cf05-4cd5-9ab5-a2519345dee3">
    <img src="https://github.com/user-attachments/assets/b2534415-9c40-4831-b293-e7f4c1029531" alt="One rule: state the fact; for each “not”, the agent decides whether to cut it, state the fact behind it, or keep it, shown in three drafts and what the agent writes: when the fact already answers it, the agent cuts the first half, so “The file isn’t missing, it’s empty.” becomes “The file is empty.” (tagged Cut); when a fact sits behind it, the agent says that fact, so “The museum is no longer free on Sundays.” becomes “The museum charges on Sundays.” (tagged Fact stated); and when the warning is the fact, the agent keeps it, so “Do not mix bleach and ammonia.” stays as written (tagged Kept)." width="880">
  </picture>
</p>

- The plugin loads the rules when a session starts, so the agent's first draft follows them.
- When the agent saves a `.md`, `.txt`, or locale file, the plugin checks what the save added, and the agent rewrites the flagged sentences it composed. dsh has no such check.
- A sentence you typed yourself stays as you wrote it. Exact quotes and wording you asked for stay too, and the agent tells you which it kept.

## Before and after

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github.com/user-attachments/assets/a9e9f988-ee3f-4f21-a561-fcb9e88a5a18">
    <img src="https://github.com/user-attachments/assets/21407bae-a4d9-4716-8736-f3b1546b3ab2" alt="Two answers to one question: without the plugin the agent writes “These are broad ranges, not deadlines.”, and with Grounded Copy it writes “These are broad ranges.”" width="880">
  </picture>
</p>

The question is ["When do children become aware of time?"](https://parenting.stackexchange.com/q/20350) by user 2221 on Parenting Stack Exchange, CC BY-SA 3.0. On 151 of the 300 questions, only the answer without the plugin held a targeted phrase. On 2, only the answer with it did.

The [pattern guide](skills/grounded-copy/references/patterns.md) has more examples.

## More help

- [Setup](skills/grounded-copy/references/setup.md): installation checks, checking a file, and troubleshooting.
- [Writing rules](skills/grounded-copy/SKILL.md): the instructions the agent reads.
- [Pattern guide](skills/grounded-copy/references/patterns.md): phrases to review and sample rewrites.
- [Contributing](CONTRIBUTING.md): how to propose changes.
- [License](LICENSE): AGPL-3.0-only. [NOTICE](NOTICE) carries the copyright.
