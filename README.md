# repo-dir-sync

A small, dependency-free utility for synchronising a library directory between a central
library repository and any number of other git repositories that embed a copy of it.

This is useful when a library is to be shared across projects as plain source (no package
manager involved): each project contains a full copy of the library directory, changes may
be made in any project, and this tool moves them back and forth via the central library
repository.

## How it works

- The **lib repo** is the repository containing this script; it holds the reference copy of
  the library directory and one dedicated branch per synchronised repository.
- Each **other repo** contains its own copy of the library directory (its name and location
  within that repo are arbitrary).
- **pull**: changes made to the library copy in another repo are pulled into that repo's
  branch of the lib repo (from where they can be merged into the main branch).
- **push**: the lib repo's current state of the library is pushed to another repo.

Synchronisation works by replacing the entire library directory tree with the source tree
and committing the result. The commit ids of the last synchronisation are tracked in two
files within the other repo's library directory (`.syncCommitId.remote`,
`.syncCommitId.this`), allowing relevant commit logs to be included in sync commit
messages and unsynchronised changes to be detected.

Selected content can be excluded from synchronisation (e.g. per-project configuration or
secrets); such content is restored after the tree replacement — via `git checkout` or via a
temporary backup, depending on the category (see below).

All operations are interactive: destructive steps require confirmation, and relevant
commits are displayed beforehand.

## Usage

Place `repo_dir_sync.py` in the root of your lib repo alongside a `sync.py` in which you
configure your setup:

```python
import os
from repo_dir_sync import LibRepo, OtherRepo

r = LibRepo("mylib", "MyLib",
    ignored_directories=["config"],
    fully_ignored_versioned_directories=["config/custom_config"],
    fully_ignored_unversioned_directories=["config/secrets"],
    ignored_file_glob_patterns=["**/*.generated.php"])
r.add(OtherRepo("projectA", "projectA", os.path.join("..", "projectA", "mylib")))
r.add(OtherRepo("projectB", "projectB", os.path.join("..", "projectB", "src", "mylib")))
r.runMain()
```

Then run, from the lib repo root:

    python sync.py <repoName> <push|pull>

## Configuration

`LibRepo` takes the library directory (path relative to the lib repo root) and the library
name (used in commit messages), plus optional exclusions. All ignored paths/patterns are
given **relative to the library directory itself** and apply in every repository:

| Parameter | Semantics |
| --- | --- |
| `ignored_directories` | existing files are restored via `git checkout` after a sync, but new files are added |
| `fully_ignored_versioned_directories` | fully restored to their original state via `git checkout` |
| `fully_ignored_unversioned_directories` | backed up before and restored after the sync (for unversioned content such as secrets) |
| `ignored_file_glob_patterns` | matching files (glob, `**` supported) are restored via `git checkout` |

For each other repo, `OtherRepo` takes a name (used as the command-line argument), the
dedicated branch in the lib repo, and the path to the library directory within that repo.

## Requirements

- Python 3 (standard library only)
- `git` available on the PATH
