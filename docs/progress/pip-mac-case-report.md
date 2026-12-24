# Draft: a report to pip (not posted)

State: a draft of 2026-12-24 for the user's OK (QC1, C1250). To be posted at https://github.com/pypa/pip/issues, if at all, with the user's word for its exact text. pip's issues were searched for it on 2026-12-24 ("case-insensitive uninstall", "normcase macOS uninstall" and others): none found.

Title: Upgrade and uninstall fail on macOS when a package installs two scripts whose names differ only in case

---

**Description**

A wheel can install a console script `tsvz` and a script `TSVZ`. On macOS's default file system, which is case-insensitive, they are one file, and `RECORD` lists it under both names. `pip install -U`, `pip install --force-reinstall` and `pip uninstall` of such a package then fail:

```
ERROR: Could not install packages due to an OSError: [Errno 2] No such file or directory: '/.../bin/tsvz'
```

The old version stays recorded, and the script is gone. The same command run a second time succeeds.

**Expected behavior**

The file is removed once, and the upgrade goes through at the first run.

**How to reproduce** (on a case-insensitive volume)

```
python3 -m venv v
v/bin/pip install TSVZ==5.21
v/bin/pip install -U TSVZ     # exit code 1
ls v/bin/tsvz                 # No such file or directory
v/bin/pip install -U TSVZ     # exit code 0
```

**pip version**: 26.2.2 (Python 3.11.18), and 21.2.4 (Python 3.9.6). **OS**: macOS 26, arm64, APFS (case-insensitive).

**Cause, as I read it**

`UninstallPathSet.add()` keeps each path that exists, with `os.path.normcase(tail)`. On macOS `normcase` changes nothing, so both names are kept, and `remove()` moves the file away for the first and does not find it for the second. On Windows `normcase` folds the case, so the set holds the file once.

A possible fix: skip a path in `UninstallPathSet.add()` where `os.path.samefile()` says that the set has the same file in the same directory already under a name that differs in case only.
