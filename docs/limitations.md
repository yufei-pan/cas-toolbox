# Limitations

Approved known limitations and deferrals. Reviewers: read this first, and don't raise these again.

### pip 9 cannot upgrade from or uninstall 2026.45.3 and earlier
- Kind: known limitation
- What the operator sees: upgrading from 2026.45.3 or earlier with pip 9, the pip of EL7 and EL8, stops with `configparser.DuplicateOptionError: ... option 'multicmd' in section 'console_scripts' already exists`, with or without `--user`; the name can also be `multissh3` or `tsvz`, and can change from run to run. `pip3 uninstall cas-toolbox` of those releases stops the same way, always naming `multicmd`. The installed release keeps working. `pip3 install -U pip` once (`--user` for a user install) clears it, measured on EL7 and EL8.
- Why: pip 9 parses the installed release's `entry_points.txt` with a parser that folds case, and those releases list `multiCMD` and `multicmd`, `multiSSH3` and `multissh3`, `TSVZ` and `tsvz`. Nothing in a new release can change the old metadata.
- Revisit when: EL's stock pip stops being 9, or never.
- Approved: 2026-11-06, the user chose "Known limitation (Recommended)".

### Mixed-case commands in a venv with a space in its path
- Kind: known limitation
- What the operator sees: With pip 10 or later, in a venv whose path has a space or is too long for the kernel's `#!` line, `multiCMD`, `multiSSH3` and `TSVZ` do not start (the error varies: "bad interpreter", `import: command not found`): use `multicmd`, `multissh3` and `tsvz`. With pip 9 no command starts in such a venv, as in earlier releases. uv and system or `--user` installs are not affected.
- Why: pip writes a plain `#!<python>` line into a script file and a `/bin/sh` wrapper only for an entry point. A launcher that delegates to the lowercase twin overwrites it on a case-insensitive disk under uv. One that execs `mcmd` or `mssh` works, but prints that name for `-V`, breaks `python3 $(which multiCMD)`, and TSVZ has no such sibling.
- Revisit when: someone hits it.
- Approved: 2026-11-06, the user chose "Known limitation (Recommended)".

### On a Mac, `pip` stops at an upgrade or an uninstall
- Kind: known limitation
- What the operator sees: On a Mac's usual disk, `pip install -U` and `pip uninstall` of a release without a macOS wheel end with `No such file or directory: .../bin/tsvz` (or `bin/multissh3`, `bin/multicmd`), with pip 26.3 and later on every run. Those are cas-toolbox 2026.52.1 and earlier, multiSSH3 6.87, TSVZ 5.27 and multiCMD 1.83 and earlier. From a release with that wheel, both go through. cas-toolbox stops once more at the upgrade in which a pinned tool gets its first one.
- The way out, once: remove `tsvz`, `multissh3` and `multicmd` from the folder that the message names, run `pip uninstall cas-toolbox multiSSH3 TSVZ multiCMD`, and install again. For a tool installed alone, remove the file that the message names and run the same command again. With pipx, uninstall and install: `pipx reinstall` leaves `tsvz`, `multissh3` and `multicmd` out until it is run a second time. `uv` upgrades as it is.
- Why: those releases install `tsvz` and `TSVZ`, `multissh3` and `multiSSH3`, `multicmd` and `multiCMD`, which are one file each on such a disk, and pip's list of the installed files names it twice. Nothing in a new release can change the list of the installed one.
- Revisit when: pip takes such names for one, or a script that updates a Mac fails on it.
- Approved: chief's decision C1250, 2026-12-24 (not the user's words), on what was known up to pip 26.2; C1263 of the same day, a second wheel for macOS, left this part of it.

### `pip3 uninstall cas-toolbox` removes the commands and leaves the tools
- Kind: known limitation
- What the operator sees: `pip3 uninstall cas-toolbox` removes all 17 commands and leaves the nine tools installed. A plain `pip install multiCMD` then does nothing; `pip3 install -U --force-reinstall --no-deps multiCMD`, and the same for each other tool, brings its commands back. 2026.45.3 does the same.
- Why: the toolbox owns those command files. Without that, the upgrade from 2026.45.3 left 0 of 17 commands, and `uv tool install` and `pipx install` refused the package.
- Revisit when: the toolbox stops owning commands.
- Approved: 2026-11-06, the user chose "Known limitation (Recommended)".

### EL7 and EL8's stock pip leaves an old version behind on a --user upgrade
- Kind: known limitation
- What the operator sees: on EL7 or EL8, an operator who skips the README's `python3 -m pip install --user -U pip` step and runs
  `pip3 install --user -U cas-toolbox` gets the new version installed beside the old version's record. A later
  `pip3 uninstall cas-toolbox` removes the commands but leaves the old version listed, and `pip3 install --user cas-toolbox` answers
  "Requirement already satisfied" and brings nothing back. Recovery: run `pip3 uninstall cas-toolbox` again until pip says it is not
  installed, then install again. A venv, a system-wide install, and an upgrade to a pinned version are not affected.
- Why: Red Hat's `remove-existing-dist-only-if-path-conflicts.patch` to python3-pip 9.0.3 (and the python38/python39 pips) skips
  the uninstall of a version that lives in the user site. Nothing in our package can change how that pip upgrades. No report was
  filed with Red Hat: RHEL 8.10 is in its Maintenance Support phase (urgent and selected high-priority bug fixes only), RHEL 7 is
  past it, and RHEL 9's stock pip (21.3.1, checked on Rocky 9 on 2026-11-10) uninstalls the old version as it should.
- Revisit when: our operators leave EL7 and EL8 (RHEL 9 and later are not affected).
- Approved: 2026-11-08, the user chose "Approve (Recommended)"; 2026-11-10, no Red Hat report, the user's words: "they are not
  going to fix RHEL 8 any more as it is fixed in RHEL9 so I think we can make that a KL item".
