---
description: Show or change the grounded-copy writing mode
argument-hint: chat|copy|off
disable-model-invocation: true
---

Run one command below, in `sh`, or in PowerShell on Windows without `sh`. Match the user's argument to `chat`, `copy`, or `off`. For an empty or unknown argument, run the status command. Limit the operation to the profile setting.

Tell the user the first line of the output, and follow the rest yourself.

`chat`:

```bash
sh '${CLAUDE_PLUGIN_ROOT}/hooks/run.sh' grounded_tracker.py --set chat
```

`copy`:

```bash
sh '${CLAUDE_PLUGIN_ROOT}/hooks/run.sh' grounded_tracker.py --set copy
```

`off`:

```bash
sh '${CLAUDE_PLUGIN_ROOT}/hooks/run.sh' grounded_tracker.py --set off
```

Status:

```bash
sh '${CLAUDE_PLUGIN_ROOT}/hooks/run.sh' grounded_tracker.py --status
```

On Windows without `sh`, run the matching PowerShell command. The `&` call operator starts the quoted launcher path:

```powershell
& '${CLAUDE_PLUGIN_ROOT}\hooks\run.cmd' grounded_tracker.py --set chat
& '${CLAUDE_PLUGIN_ROOT}\hooks\run.cmd' grounded_tracker.py --set copy
& '${CLAUDE_PLUGIN_ROOT}\hooks\run.cmd' grounded_tracker.py --set off
& '${CLAUDE_PLUGIN_ROOT}\hooks\run.cmd' grounded_tracker.py --status
```

Use the selected command exactly as written. Keep user-supplied text out of the shell command. For an unknown argument, report the rejected value and the current profile. Leave the saved setting unchanged.

The mode is saved only when the first line starts with `grounded profile:` and names the mode the user chose. The lines after it are the instructions for that mode. They apply from this turn forward and replace the earlier grounded-copy policy for the session.

No output means Python 3 was not found and nothing changed. Tell the user to install Python 3 and run the command again. Any other first line says why the mode was not saved.

If the plugin path still contains a literal dollar-brace placeholder, report that path substitution failed and stop.
