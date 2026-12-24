# Draft: a report to pip (not posted)

State: a draft of 2026-12-24 for the user's OK (QC1, C1250; run again on pip 26.3.1 the same day). It is an outside post: only with the user's word for its exact text. pip's AI_POLICY.md wants a person to take part, so the user would post it at https://github.com/pypa/pip/issues and answer there. Two older issues touch it and are named below; no open one is this fault.

Title: On macOS, a package with two scripts whose names differ only in case can no longer be upgraded or uninstalled

---

**Description**

A package that installs the scripts `demo` and `Demo` has one file for both on macOS's default, case-insensitive disk, and `RECORD` lists it under both names. `pip uninstall`, `pip install -U` and `--force-reinstall` then fail with `FileNotFoundError` for the second name.

Up to 26.2.2 the failed run had removed the file, so a second run went through. From 26.3 on the file is put back after the failure, so no run goes through any more, however often it is repeated.

We hit it with our own packages: `pip install -U TSVZ` (scripts `tsvz` and `TSVZ`) fails on every Mac.

**Expected behavior**

The file is removed once, and the uninstall goes through.

**pip version**: 26.3.1 and 26.3 (every run fails); 26.2.2 and 21.2.4 (the first run fails). **Python version**: 3.11.18. **OS**: macOS 26.6.2, arm64, APFS (case-insensitive).

**How to Reproduce**

`it/setup.py`:

```python
from setuptools import setup
setup(name="it", version="1.0", py_modules=[], entry_points={"console_scripts": ["demo = calendar:main", "Demo = calendar:main"]})
```

```
python3 -m venv v
v/bin/pip install pip==26.3.1
v/bin/pip install ./it          # exit code 0
v/bin/pip uninstall -y it       # exit code 2
v/bin/pip uninstall -y it       # exit code 2 again
```

**Output**

```
  File ".../pip/_internal/req/req_uninstall.py", line 437, in remove
    moved.stash(path)
  File ".../pip/_internal/req/req_uninstall.py", line 275, in stash
    shutil.move(path, new_path)
FileNotFoundError: [Errno 2] No such file or directory: '.../v/bin/demo'
```

`UninstallPathSet.add()` tells paths apart by `os.path.normcase()`, which changes nothing on macOS, so both names are kept and the file is moved away twice.

#5913 left open whether names that differ only in case count as duplicates on such a disk; this is a real case of it. #4771 (closed) was the same pair of names with another error.
