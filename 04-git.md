# 04 · Git

[← All topics](README.md)

## Questions

### What is Git?
**Definition:** Git is a version control tool. It saves every change in our code.

- We can see the full history and go back to an old version.
- Every developer has a full copy on their laptop.
- We share code through GitHub.

### Git vs GitHub?
| Git | GitHub |
|---|---|
| A tool on our laptop that saves versions | A website that stores Git projects online |
| Works offline | Adds pull requests, reviews, GitHub Actions |

### What are the 3 areas in Git?
1. **Working folder:** where I edit files.
2. **Staging area:** files I picked with `git add`.
3. **Repository:** saved with `git commit`.

Then `git push` sends the commits to GitHub.

### `git fetch` vs `git pull`?
| `git fetch` | `git pull` |
|---|---|
| Downloads new changes | Downloads **and merges** them |
| Doesn't touch my files | Updates my branch |

### Merge vs rebase?
| Merge | Rebase |
|---|---|
| Joins branches with a merge commit | Moves my commits on top of the other branch |
| Keeps the full history | History is one straight line |
| Safe on shared branches | Never on branches other people use |

### How do you fix a merge conflict?
1. Git marks the conflict in the file with `<<<<<<<`, `=======` and `>>>>>>>`.
2. I keep the right code and delete the marks.
3. `git add` the file, then `git commit`.

### `git reset` vs `git revert`?
| `git reset` | `git revert` |
|---|---|
| Moves the branch back; can delete commits | Makes a **new** commit that undoes an old one |
| Only on my own laptop | Safe on shared branches |

### What is `git stash`?
**Definition:** `git stash` saves my unfinished changes for later.

- Then I can switch to another branch.
- `git stash pop` brings the changes back.

### What is cherry-pick?
**Definition:** `git cherry-pick <commit>` copies **one** commit from another branch into my branch.

- Example: copy one bug fix from `main` to a release branch.

### What branching strategy do you use?
**Answer:** Short feature branches from `main`.

1. Create a branch for the feature.
2. Open a pull request when it's ready.
3. A teammate reviews it and the pipeline must pass.
4. Merge it into `main`.

### What is a pull request?
**Definition:** A request to merge my branch into another branch.

- Teammates review the code.
- CI checks must pass before merging.

### How do you protect the main branch?
**Answer:** With branch protection rules.

- Nobody can push directly to `main`.
- A review is required.
- The pipeline must pass.

### What is `.gitignore`?
**Definition:** A file that lists what Git should **not** save.

- Examples: `node_modules/`, `.env` (passwords), `*.tfstate` (Terraform state).

---

## Say it with my project

- **Branch protection:** "In my DevSecOps pipeline repo I made the pipeline a required check. A pull request can't be merged until lint and tests pass."
