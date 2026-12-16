# Contributing

Choose one pattern or one language for each pull request. Explain the writing problem and show the sentence your change should catch.

## Add a pattern

1. Link to a published example, or attach a screenshot in the pull request.
2. Add a sentence to `skills/grounded-copy/tests/bad-samples.md` that your new rule catches.
3. Look for ordinary factual uses of the same wording. Describe any matches that readers might need to keep.
4. Add a draft and rewrite to `skills/grounded-copy/references/patterns.md`. Check that the rewrite passes.
5. Add the rule's name to one group in `GROUPS` in `copy_lint.py`. The group sets the profile that runs the rule and the sentence its findings print.

Each rule reports every match under the profiles its group names: `--profile chat` runs the `chat` groups, and `--profile copy` or no option runs every rule. If a task needs wording that a rule rejects, the writer can use the `off` profile. A manual checker run still reports that wording.

## Add a language

Follow the same steps for each new rule. Explain whether it matches a list of phrases or a sentence pattern. Include examples of factual wording that it also matches.

## Edit documentation

Write for someone trying to use the tool. Explain the task, give the command, and describe what happens next. Use verified facts. Label invented examples so readers can distinguish them from product claims.

Run the copy checker on changed prose. The READMEs, the writing rules, the pattern guide, and the setup guide quote rejected wording on purpose. Check each finding in those files, then run:

```bash
python3 scripts/check_citations.py
```

If you changed a quoted example, record the new findings with `python3 scripts/check_citations.py --write`. Review the diff in `tests/citations-baseline.txt`. Findings in ordinary prose need a rewrite. Keep the checker and its rules intact.

After a skill or reference edit, rebuild the generated host packages:

```bash
python3 scripts/build_codex_adapter.py
python3 scripts/build_codex_adapter.py --check
python3 scripts/build_dsh_adapter.py
python3 scripts/build_dsh_adapter.py --check
python3 scripts/build_antigravity_adapter.py
python3 scripts/build_antigravity_adapter.py --check
python3 scripts/build_gemini_adapter.py
python3 scripts/build_gemini_adapter.py --check
```

Commit the generated files too. For a `SKILL.md` edit, also run `python3 hooks/grounded_activate.py --self-test`; the hooks read some headings and bullet labels directly.

## Change the checker

The checker uses the Python 3 standard library. Keep regular expressions bounded and preserve the exit codes: `0` for a pass, `1` for findings, and `2` for command or file errors.

Submit checker changes with the relevant sample-file changes. The bad samples must return `1`; the good samples must return `0`. Run the existing tests that cover the change. Add tests when they verify new behavior or a bug fix.

The sample files are in `skills/grounded-copy/tests/`. The Python test suites are in the root `tests/` directory. `skills/grounded-copy/` is the source for every package. The builders copy it into `dist/codex/grounded-copy`, `dist/dsh/grounded-copy`, `dist/antigravity/grounded-copy`, and `dist/gemini/grounded-copy`.

`.gitattributes` sets LF for most files and CRLF for `.cmd` and `.ps1` files. The builder compares bytes, so an older clone can report line-ending differences. Inspect `git diff`, run `git add --renormalize .`, and review the staged changes.

## Release

A release publishes the same version to every host. Run each step from the repository root.

1. Set the new version in all eight manifests:
   - `package.json`
   - `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json`
   - `.agents/plugins/marketplace.json`
   - `dist/codex/grounded-copy/.codex-plugin/plugin.json`
   - `dist/antigravity/grounded-copy/plugin.json`
   - `dist/gemini/grounded-copy/gemini-extension.json`
   - `dist/dsh/grounded-copy/package.json`

   `grep -rn '"version"' --include='*.json' .` lists them.
2. Add the release notes at the top of `RELEASE_NOTES.md`, in English and Simplified Chinese.
3. Rebuild the packages and run every check from this guide: the four adapter builds with `--check`, `python3 hooks/grounded_activate.py --self-test`, `python3 scripts/check_citations.py`, and `python3 -m unittest discover -s tests -p 'test_*.py'`.
4. Commit as `Release vX.Y.Z`, push `main`, then tag and push the tag:

   ```bash
   git tag -a vX.Y.Z -m vX.Y.Z
   git push origin vX.Y.Z
   ```

5. Create the GitHub release from the tag, with the new section of `RELEASE_NOTES.md` as its notes.
6. Publish the dsh package to npm, which the dsh desktop app installs from. Publishing needs an owner of `dsh-grounded-copy`; `npm owner ls dsh-grounded-copy` lists them.

   ```bash
   cd dist/dsh/grounded-copy && npm publish
   ```

   `npm view dsh-grounded-copy version` then shows the new version.
