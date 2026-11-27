# repo-dir-sync

A small, dependency-free utility for synchronising a library directory between a central
library repository and any number of other git repositories that embed a copy of it.

This is useful when a library is to be shared across projects as plain source (no package
manager involved): each project contains a full copy of the library directory, changes may
be made in any project, and this tool moves them back and forth via the central library
repository.

## How it works

- The **lib repo** is the repository containing the main/reference copy of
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

## Requirements

- Python 3 (standard library only)
- `git` available on the PATH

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

Regular usage then involves running the sync script from the lib repo as follows:

    python sync.py <repoName> <push|pull>

### Initial Setup

To initialise a new *other repo* for synchronisation, take these steps:

 * Create its dedicated branch in the lib repo (e.g. `git checkout -b projectA`).
 * Add an empty library directory to the other repo (e.g. `mkdir ../projectA/mylib`).
 * Run the initial sync from the lib repo to the other repo:

        python sync.py projectA push


> [!IMPORTANT]
> Make sure the target repository contains a .gitignore file that appropriately
> ignores any content that is also ignored by the lib repo 
> (e.g. temporary backup files, secrets, etc.), i.e. the other repo should
> have a "matching" `.gitignore` file.  
> Otherwise, you may end up adding unwanted files to the other repo's git history.

#### Manual Setup After the Fact

If you have manually copied the library directory at some point in the past and
have already started making changes to it, you can still set up synchronisation
and make it work with the existing content.  
As long as you know which commit id the original content you copied came from,
all you have to do is create the `.syncCommitId.remote` file in the other repo's
library directory and put that commit id into it.  
Similarly, create the `.syncCommitId.this` file and add the commit id that contained
the (unmodified) content you had copied.

### Configuration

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

### Things to Keep in Mind

* Before you do a sync, make sure that 
  * the git state in both repo's is clean.
  * the other repo is on the branch whose state you want to synchronise.  
    There is deliberately no restriction, as you might want to synchronise to/from any branch in the other repo.
    By contrast, the lib repo uses a dedicated branch for each repo, and the sync script will automatically switch to it.

* The tool can sync in both directions, but for every sync, there can only be changes on one side.
  The tool detects if this is not the case and will abort the operation.
  * If you have created a situation where there are changes on both sides, the best approach is to temporarily undo the changes in the lib repo and reintroduce them later. The steps are as follows (assuming you are in lib repo on `projectA` branch, which you want to synchronise):
    1. Archive the changes on the lib repo's branch on a new branch. (`git branch projectA-archive projectA`)
    2. Undo the changes on the lib repo's branch. (`git reset --hard <commit>`, where `<commit>` is the id the other repo's `.syncCommitId.remote` file contains)
    3. Pull the changes from the other repo into the lib repo's branch.
    4. Merge the archived changes back into the lib repo's branch and resolve any conflicts. (`git merge projectA-archive`)
    5. Push the merged changes back to the other repo.

* The synchronisation is based on the referenced commits remaining intact.
  Never rewrite the history in either repo (via git rebase/amend, by squashing PRs, etc.) in a way that would change/remove
  the commit ids referenced in the `.syncCommitId.remote` and `.syncCommitId.this` files.
  This would break the synchronisation and require manual intervention to fix.

* You can undo a sync operation at any time by undoing the commits performed by the tool in both repositories via `git reset --hard`.
