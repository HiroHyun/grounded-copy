# Setup

Start with the installation commands in the [English README](https://github.com/HiroHyun/grounded-copy#readme) or [中文说明](https://github.com/HiroHyun/grounded-copy/blob/main/README.zh.md). This guide explains how to check an installation, fix a problem, update, and run the checker in a project.

## Check your installation

In Claude Code, run `/grounded-copy:grounded`. In Codex, run `$grounded-profile status`. In dsh or Gemini CLI, run `/grounded`. In Antigravity, ask the agent to run `grounded-profile` with `status`. The result shows the active profile and where the setting is saved.

Then check that the hooks run:

- **Claude Code, Codex, and Gemini CLI:** ask the agent: Save "The file isn't missing, it's empty." to `test.md`. The host shows a message that grounded-copy kept 1 sentence you wrote.
- **Antigravity and dsh:** start a new session and ask which grounded-copy profile is active. The agent answers with the saved profile, `chat` by default, since the rules it loaded name it.

The Skills CLI installation includes the writing rules, examples, checker, and sample files. The Claude Code, Codex, Antigravity, and Gemini CLI packages add a saved profile, rules in every session, a reminder with each prompt, and the check on saved files. The dsh package adds the saved profile and puts the rules in the agent's instructions.

## Troubleshooting

### The plugin is installed, but reminders are missing

Check the active profile first. The `off` profile produces empty hook output. Check that the host has enabled the plugin's hooks and approved them where required. Reload the plugin or start a new session after changing hook files.

The hooks need Python 3, and without it they exit quietly. On macOS and Linux, the launcher tries `python` and then `python3` and uses the first one that is Python 3. On Windows, it runs `python` whatever its version, so make `python` start Python 3. Make the command available to the host.

### The checker reports a sentence you need to keep

Type or paste the sentence into the chat as a message, then ask the agent to save the file again. The check on saved files lets a sentence you typed through. For a whole text that needs such wording, use `off`.

The checker matches text patterns, and some phrases also have ordinary factual uses. Read the sentence in context and preserve its meaning. Running the checker manually still reports the same matches.

Rules scan each line, then each paragraph for a phrase that wraps onto the next line. A finding carries the line where the phrase starts. The `dash-pair-list` rule scans paragraphs too and can find a list whose opening and closing dashes are on different lines.

### Claude Code shows a literal `${CLAUDE_PLUGIN_ROOT}`

The host did not substitute the plugin path. Check the plugin configuration before running the command again.

### Codex cannot find the hook script

An error naming `/hooks/run.sh` or `\hooks\run.cmd` can mean that `PLUGIN_ROOT` is empty or missing from the hook environment. Check that Codex has loaded and enabled the plugin.

### Claude Code shows a duplicate skill

When both the Skills CLI copy and the plugin are installed, Claude Code may show `grounded-copy@skills-dir` as `Not loaded`. The active plugin supplies the skill and hooks. Check the plugin's status before reinstalling.

## Update

| Installed through | Run |
|---|---|
| Claude Code plugin | `claude plugin marketplace update hirohyun-plugins`, then `claude plugin update grounded-copy@hirohyun-plugins` |
| Codex plugin | `codex plugin marketplace upgrade hirohyun-plugins` |
| Antigravity plugin | `git pull` in a clone, then re-run `agy plugin install ./dist/antigravity/grounded-copy` (or copy the folder again) |
| Gemini CLI extension | `git pull` in a clone. A linked install picks up the change. For a copied install, run `gemini extensions uninstall grounded-copy`, then `gemini extensions install ./dist/gemini/grounded-copy` |
| Skills CLI | `npx skills update grounded-copy -g` |
| dsh package | the install command again, or `git pull` in a clone, then restart dsh |

Codex stops a download after 30 seconds. If the upgrade times out, run it again. If it keeps failing, run `codex plugin marketplace remove hirohyun-plugins` and install again. Your saved mode stays.

After updating a plugin, reload it and start a new session to load the revised rules. For a manually copied skill, replace the complete skill directory so its references stay in sync.

## Install from a clone

The launchers need Python 3. The Skills CLI also needs Node.js and `npx`.

Clone the repository and preview the install commands:

```bash
git clone https://github.com/HiroHyun/grounded-copy
cd grounded-copy
python3 install.py --dry-run
```

Install the skill for your user account through the Skills CLI:

```bash
python3 install.py --skills-only
```

A skill loads when the agent judges it relevant. To have every session apply it, add `--always-on`:

```bash
python3 install.py --skills-only --always-on
```

The installer writes a short marked block into `~/.claude/CLAUDE.md` and `~/.codex/AGENTS.md`. It skips a host that gets its plugin in the same run, since the plugin already loads the rules. Run the command again to refresh the block. `--uninstall` removes it.

Run `python3 install.py --help` to see all options. The installer prints each host command before running it.

## Other ways to install

The README lists the install command for each agent. These cover the cases it leaves out:

- **dsh without a `dsh` command on your PATH:** run `npx @deepseek-ai/dsh` in its place. To install from a clone, add `./dist/dsh/grounded-copy` from the clone's root in place of the GitHub name.
- **dsh desktop app:** `npm view dsh-grounded-copy version` shows which version its npm package holds.
- **Gemini CLI from a clone you keep:** `gemini extensions link ./dist/gemini/grounded-copy` uses the folder in place.

## Chat apps

A chat app with no plugin support, such as the Claude or ChatGPT website, can follow the rules too. Copy sections from [the writing rules](../SKILL.md) into the app's custom instructions or a project's instructions. "The one banned move" carries the main rule on its own. Add "Scope and precedence", "Sourcing", and "Suspended lists" for the full everyday rules, and "Marketing register" for product pages.

## Profile lifecycle

A profile is a saved writing mode: `chat`, `copy`, or `off`. The README says [which one to use and how to switch](https://github.com/HiroHyun/grounded-copy#choose-a-writing-mode) in each agent.

The setting stays saved across restarts. Each host uses its own file:

| Host | Setting file |
|---|---|
| Claude Code | `$CLAUDE_CONFIG_DIR/grounded-copy/profile`, or `~/.claude/grounded-copy/profile` by default |
| Codex | `$CODEX_HOME/grounded-copy/profile`, or `~/.codex/grounded-copy/profile` by default |
| Antigravity | `$ANTIGRAVITY_CONFIG_DIR/grounded-copy/profile`, or `~/.gemini/config/grounded-copy/profile` by default |
| Gemini CLI | `$GEMINI_CLI_HOME/.gemini/grounded-copy/profile`, or `~/.gemini/grounded-copy/profile` by default |
| dsh | `$DSH_HOME/grounded-copy/profile`, or `~/.dsh/grounded-copy/profile` by default |

What each profile adds to a session:

| Profile | Bytes at session start | Turn reminder |
|:---:|:---:|:---:|
| `chat` (default) | 3,196 | 162 bytes |
| `copy` | 5,327 | 162 bytes |
| `off` | 0 | none |

Those counts are the rules themselves. The hook adds 130 more bytes for its header and switch line.

The plugin reads this file at session start and after context compaction. It adds the selected writing rules to the agent's context. Each prompt also gets a short reminder of the profile. In dsh, the rules sit in the agent's instructions, and a new setting applies from the next reply.

A successful switch saves the setting and prints the instructions that apply from that point forward. In dsh, it prints only the status line. Earlier instructions remain visible in the conversation. The new instructions tell the agent which profile to follow now.

Use the profile command to change modes during a session. A manual edit of the setting file changes the next reminder, but the full rules load at the next session start.

### Enforcement boundary

The session hook and the prompt hook give the agent instructions. A third hook runs the [check on saved files](#check-files-as-the-agent-saves-them). A chat reply reaches you with no scan. To check any other file, run `copy_lint.py` on it or add it to your project's CI.

The `off` profile stops the session rules, the turn reminder, and the check on saved files. You can still run the checker yourself. Your explicit instructions always take priority over the skill.

### Reading and restoring the preference

For troubleshooting Claude Code from a repository clone:

```bash
python3 hooks/grounded_tracker.py --status
python3 hooks/grounded_tracker.py --set chat
```

These commands use the Claude Code setting path. Use `$grounded-profile` in Codex to change the Codex setting.

A missing, unreadable, oversized, or invalid setting file resolves to `chat`. An older saved value of `technical` also resolves to `chat`. Reading a setting leaves the file unchanged.

The Claude slash command handles an unknown argument by showing status and reporting the rejected value. It keeps the current setting.

## Check a file

From a clone of this repository, run:

```bash
python3 skills/grounded-copy/scripts/copy_lint.py draft.md
```

Use `python` if that is your Python 3 command. You can pass several file paths in one call. Add `--profile chat` to check everyday writing. With no option, or with `--profile copy`, the checker runs every rule.

Each finding gives the file, the line, the matched text, and a rule name in brackets. Under each group of findings the checker prints one sentence that says how to rewrite them.

| Exit code | Meaning |
|---|---|
| `0` | The checker found no matches. |
| `1` | The file contains wording to review. |
| `2` | The command arguments or a file could not be read correctly. |

For a Codex plugin installation, the checker is also in the plugin cache:

```bash
python3 ~/.codex/plugins/cache/hirohyun-plugins/grounded-copy/<version>/skills/grounded-copy/scripts/copy_lint.py draft.md
```

Use the version shown by `codex plugin list` in place of `<version>`.

## Add the skill to a project

Copy `skills/grounded-copy/` into `.style/grounded-copy/` in your project. Keep the whole directory so the examples and checker remain available.

```text
.style/grounded-copy/
├── SKILL.md
├── references/
├── scripts/copy_lint.py
└── tests/
```

Add this instruction to the project's `CLAUDE.md`, `AGENTS.md`, or the instruction file used by your agent:

```markdown
Read `.style/grounded-copy/SKILL.md` when writing or editing prose.
Select facts relevant to the task, keep claims accurate, and follow the user's requested style.
Run `python3 .style/grounded-copy/scripts/copy_lint.py --profile chat <changed files>`.
Rewrite the flagged sentences you composed and rerun the check. Keep the checker intact.
```

For product pages and marketing copy, put `--profile copy` in that command.

### Check files in CI

Add a command for the files your project publishes:

```bash
python3 .style/grounded-copy/scripts/copy_lint.py README.md content/product.md
```

Use your actual file paths. Add `--profile chat` to check everyday writing; with no option the checker runs every rule. Configure the CI job to fail on a nonzero exit code. This makes the same check available for edits from any contributor. A custom host hook can also call the checker, but its file paths and input format depend on the host.

A finding prints as the file, the line, the matched text, and the rule name in brackets. Version 0.7.0 changed that line, so update a script that reads the earlier form.

## Check files as the agent saves them

The Claude Code, Codex, Antigravity, and Gemini CLI packages check each prose file the agent saves. Claude Code, Codex, and Gemini CLI run the checker after the write or edit finishes; Antigravity checks proposed writes and edits in `PreToolUse` before they reach disk. In every host, the hook checks only the text that save adds, under your saved profile, and returns findings so the agent rewrites the flagged sentences. Text already in the file stays untouched. The `off` profile skips the check.

In Claude Code, the hook also checks the lines a Bash command adds to a prose file, when Claude Code records that command's changes. It records them by default in auto and bypassPermissions mode when it has the agent edit files through Bash. To record them in every mode, add `"bashEditDiffEnabled": true` to your user settings file, `~/.claude/settings.json`. This needs Claude Code 2.1.269 or later, and a repository's settings cannot turn it on.

The hook checks `.md` and `.txt` files and any file under a `locale` or `locales` folder.

A sentence you typed in the session passes. The hook reads your messages from the session transcript and keeps a flagged sentence when it equals one of your sentences, a span you put in quotation marks, the text after a colon, or one of your list items. When a save holds only kept sentences, the host shows you a short message and the agent hears nothing. Antigravity shows no message.

In Codex, approve the new hook when the app asks for a review.

If you added this hook by hand from an earlier version of this guide, remove that entry. The plugin registers the hook now, and a second entry checks each save twice.

A skill installed with no plugin has no hooks. To add the check there, put the hook in your Claude Code `settings.json` and point it at a clone of this repository:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit|MultiEdit|Bash",
        "hooks": [
          {
            "type": "command",
            "command": "sh \"/path/to/grounded-copy/hooks/run.sh\" grounded_gate.py"
          }
        ]
      }
    ]
  }
}
```

On Windows, Claude Code runs hooks in Git Bash when it finds one. Use the `sh` command above there too, with a path such as `C:/path/to/grounded-copy/hooks/run.sh`. On Windows with no Git Bash, hooks run in PowerShell, and the command is `cmd /d /c "C:\path\to\grounded-copy\hooks\run.cmd" grounded_gate.py; exit $LASTEXITCODE`. That `cmd` form fails under Git Bash.

On Codex, add the entry to `config.toml`. Point it at the `hooks` folder of the Codex package, which reads the Codex profile:

```toml
[[hooks.PostToolUse]]
matcher = "apply_patch"

[[hooks.PostToolUse.hooks]]
type = "command"
command = 'sh "/path/to/grounded-copy/dist/codex/grounded-copy/hooks/run.sh" grounded_gate.py'
commandWindows = '''cmd /d /c ' "C:\path\to\grounded-copy\dist\codex\grounded-copy\hooks\run.cmd" grounded_gate.py'; exit $LASTEXITCODE'''
```

Codex passes the hook the patch it applied, and the hook checks each file that patch added, updated, or moved.

Codex runs Windows hooks through PowerShell. The installed plugin reads its root from `$env:PLUGIN_ROOT`. In the manual entry above, single quotes keep path characters literal; write an apostrophe in the path as two apostrophes. Keep the space before the quoted path so `cmd /c` preserves its quotes. `/d` suppresses cmd.exe AutoRun commands.

On Windows, `exit $LASTEXITCODE` preserves the gate's exit code `2` through PowerShell. Codex uses that code to return findings to the agent. A command that omits it exits `1` when the gate reports findings, and Codex records a hook failure.

Limits:

- A draft you pasted counts as your text.
- In Claude Code, a Bash command is checked only when Claude Code records its changes, on up to five files per command. Files outside a Git repository, files Git ignores, files in submodules, background commands, and PowerShell commands go unchecked.
- When another program or Bash command changes a file while a Bash command runs, the hook checks that change as the command's own.
- In Codex, a file the agent writes through a shell command goes unchecked.
- In Claude Code, text you type into a permission prompt or a plan-rejection box reaches the transcript as a tool result, and the hook leaves tool results out. Send such a sentence as a normal message.
- In the Codex app, a plan you approved reaches the agent as a message from the app. The hook leaves that message out, so a sentence of the plan earns no pass.
- The pass relies on the mark each host puts on a typed prompt in its transcript, and none of the four hosts documents that format. A version with no such mark gives no pass, and every finding reports.
- The hook trusts the transcript file. The skill's integrity rules forbid an agent from writing to it.

## Turn off or remove an installation

To pause the writing rules, select the `off` profile. To remove what the installer added to Claude Code, Codex, and the Skills CLI, run this from a repository clone:

```bash
python3 install.py --uninstall --dry-run
python3 install.py --uninstall
```

Review the preview to see which host commands will run. For the other agents, run:

| Installed in | Run |
|---|---|
| Antigravity | `agy plugin uninstall grounded-copy` |
| Gemini CLI | `gemini extensions uninstall grounded-copy` |
| dsh | `dsh plugin --profile <profile> remove dsh-grounded-copy`, then restart dsh. In the desktop app, uninstall it on the Plugins page |

Versions up to 1.0.0 of the installer added the skill to the folder you ran them in. To remove that copy, run `npx skills remove grounded-copy` in that folder. A skill copied manually into a project can be removed with its instruction-file entry.
