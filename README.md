# Personal skills

Portable skills for agents that read `SKILL.md` files. Each skill lives under
`skills/<name>/` alongside any templates and references it uses.

The installer copies skills into `~/.agents/skills` by default
(`%USERPROFILE%\.agents\skills` on Windows). Agents that scan this shared
directory can use the same installation. For other locations, use
[`--skills-dir`](#choose-a-skills-directory).

## Requirements

- Git
- Python 3.9 or newer (standard library only; nothing to `pip install`)
  - Linux: usually preinstalled; otherwise install your distribution's `python3` package.
  - macOS: `xcode-select --install` provides `git` and `python3`, or use Homebrew.
  - Windows: `winget install Git.Git Python.Python.3.12`, then open a new terminal.
    Native Windows, WSL and Git Bash are all supported.

## Install on a fresh machine

Linux and macOS:

```bash
git clone https://github.com/killedoxygen/personal-skills.git "$HOME/.local/share/personal-skills"
python3 "$HOME/.local/share/personal-skills/install.py"
```

Windows (PowerShell):

```powershell
git clone https://github.com/killedoxygen/personal-skills.git "$env:LOCALAPPDATA\personal-skills"
py -3 "$env:LOCALAPPDATA\personal-skills\install.py"
```

If the `py` launcher is missing, use `python` instead. Add `--dry-run` to preview
changes. Reload skills or restart your agent if needed.

## Choose a skills directory

Pass the exact directory your agent scans. For example, from the clone, run
`python3 install.py --skills-dir /path/to/skills` or
`py -3 install.py --skills-dir 'C:\path to\skills'` in PowerShell.
Each skill goes directly under that directory as `<name>/SKILL.md`.
Relative paths resolve from your current working directory.

Earlier versions used `$CODEX_HOME/skills` or `~/.codex/skills`. Existing copies
stay where they are. To keep updating them, pass that directory explicitly on
each run. The installer ignores `CODEX_HOME`.

## Update

Linux and macOS:

```bash
git -C "$HOME/.local/share/personal-skills" pull --ff-only
python3 "$HOME/.local/share/personal-skills/install.py"
```

Windows (PowerShell):

```powershell
git -C "$env:LOCALAPPDATA\personal-skills" pull --ff-only
py -3 "$env:LOCALAPPDATA\personal-skills\install.py"
```

Installed skills are copies, so rerun the installer after every pull (or after
editing a skill in the clone). Repeat `--skills-dir` if you chose a custom path.
The installer skips unchanged skills, updates its own unmodified copies and
adds new skills. It converts legacy links to this checkout into copies in
the selected directory. On Linux and macOS, `bash install.sh` runs `install.py`.

## Conflicts and backups

The installer refuses to overwrite anything it did not install unchanged: another
skill with the same name, a copy you edited locally, a file, or a link pointing
elsewhere. It lists every conflict, changes nothing, and exits with status 1. To
replace them:

```bash
python3 install.py --replace      # Windows: py -3 install.py --replace
```

Backups go in a `skill-backups` directory beside the selected skills directory.
The default location is `~/.agents/skill-backups/personal-skills-<date>-<id>/`.
To restore a backup, move the replacement aside and move the saved entry back
into the skills directory.

All skills are validated and copied to a temporary directory before any installed
skill is touched. Each skill is swapped in with a rename, with rollback attempted
if installing that skill fails. Earlier successful skills remain updated if a
later skill fails. Errors exit with status 1 and say what failed. Run only one
installer at a time; concurrent installs are not supported.

## Skills

- [continuous-security-report](skills/continuous-security-report/SKILL.md) helps maintainers follow a disclosure from the affected feature through observed impact and remediation. Includes a report template and packaging guidance.
- [plain-prose](skills/plain-prose/SKILL.md) keeps Markdown useful and cuts decorative formatting.
- [security-campaign](skills/security-campaign/SKILL.md): five instructions for sustained vulnerability research, reproducible evidence, useful handoffs, and cleanup.
- [recipe-compression](skills/recipe-compression/SKILL.md) minimizes workspace storage while preserving what another agent needs to recover, verify and continue the work through recipes, pointers and receipts.

## Add a skill

Create `skills/<name>/SKILL.md` starting with YAML front matter whose `name` is
`<name>` and which has a `description`, followed by its instructions. Commit it and
rerun the installer. The installer rejects skills with missing or mismatched front
matter before changing anything.

## Uninstall

Remove the skill directory from the selected location (by default,
`~/.agents/skills/<name>`). Each copy
contains a `.personal-skills.json` file that records its source and content hash,
which the installer uses to recognise its own unmodified copies.

## Development

```bash
python3 -m unittest discover -s tests -v
```

CI runs the tests and a real install on Linux, macOS and Windows.
