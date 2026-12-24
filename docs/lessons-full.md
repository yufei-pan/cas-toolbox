# Lessons, in full

## 2026-11-06 cas-toolbox: the mixed-case commands are script files, and the toolbox keeps owning all 17
- Changed: `multiCMD`, `multiSSH3` and `TSVZ` are no longer entry points of cas-toolbox: they are launcher files in `scripts/`, shipped with `[tool.setuptools] script-files`. The 14 other commands stay entry points.
- Why we had to change: pip 9.0.3, the pip of EL7 and EL8, reads `entry_points.txt` with a case-folding config parser, so `pip3 install -U cas-toolbox` and `pip3 uninstall cas-toolbox` stopped with `configparser.DuplicateOptionError`.
- Original design was wrong because: it took a command name for a file name only, and not for the key of a config file that a different tool reads on uninstall.
- Lesson: a meta-package that once owned commands can't simply drop them. An upgrade removes what the old release's RECORD lists after the dependencies installed theirs, which left 0 of 17 commands, and uv and pipx refuse a package with no commands.

## 2026-12-24 cas-toolbox: a wheel of its own for macOS, without the mixed-case commands
- Changed: a release has two wheels. The plain one (`py3-none-any`) is as before. The one for macOS (`py3-none-macosx_10_9_universal2`) is made from it and lacks the script files `multiCMD`, `multiSSH3` and `TSVZ`. On a Mac's usual disk those names go on working, as the disk takes `TSVZ` for `tsvz`; on a volume that tells case apart they are gone. multiSSH3, TSVZ and multiCMD get the same from their next releases on.
- Why we had to change: `RECORD` lists `tsvz` and `TSVZ`, one file on a Mac. pip moves each listed file away before it installs or removes anything, and stops at the second name. Up to pip 26.2 the file was gone after that, and a later run went through (for cas-toolbox the fourth); from 26.3 on pip puts it back, and no run goes through.
- Original design was wrong because: it took two names for two files. That holds on Linux, but not on every disk of a system the package installs on.
- Lesson: two installed names that differ only in case are one file on a disk that folds case (macOS, Windows). Where both must stay for Linux, give the other system a wheel with one of the two. The cure reaches only what is installed from it: an old `RECORD` stays as it is, and pip does not install a version again that is already there, so each old install needs one removal by hand.
