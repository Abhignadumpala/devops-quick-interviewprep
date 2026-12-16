# 04 · Git

[← All topics](README.md)

### What is Git?
> "Git is a distributed version control system. Every developer has the full history locally, and we share changes through a remote like GitHub."

### Git vs GitHub?
> "Git is the tool that tracks versions. GitHub is a hosting service for Git repos that adds pull requests, reviews, issues and Actions."

### What are the three areas in Git?
> "Working directory (my edits), staging area (`git add`) and the repository (`git commit`). Then `git push` sends commits to the remote."

### `git fetch` vs `git pull`?
> "`fetch` downloads new commits but doesn't change my files. `pull` is `fetch` plus `merge` into my current branch."

### Merge vs rebase?
> "Merge joins two branches with a merge commit and keeps the full history. Rebase replays my commits on top of the other branch, giving a straight line. I never rebase shared branches."

### How do you resolve a merge conflict?
> "Git marks the conflict with `<<<<<<<`, `=======` and `>>>>>>>`. I edit the file to keep the right code, `git add` it, then commit or `git rebase --continue`."

### `git reset` vs `git revert`?
> "`reset` moves the branch back and can drop commits, which is fine locally only. `revert` creates a new commit that undoes an old one, which is safe on shared branches."

### What is `git stash`?
> "It saves my uncommitted changes aside so I can switch branches, and `git stash pop` brings them back."

### What is cherry-pick?
> "`git cherry-pick <commit>` copies one specific commit onto my current branch, like a hotfix from main to a release branch."

### What branching strategy do you use?
> "Trunk-based or GitHub flow: short feature branches off `main`, a pull request with review and CI checks, then merge. Release branches only when we support many versions."

### What is a pull request?
> "A request to merge my branch into another. Teammates review the code and CI must pass before merging."

### How do you protect the main branch?
> "Branch protection rules: no direct pushes, required reviews and required status checks, so the pipeline must pass."

### What is `.gitignore`?
> "A file listing what Git should not track, like `node_modules/`, `.env`, `*.tfstate` and build output."

---

## Say it with my project

- **Branch protection:** "In my DevSecOps pipeline repo I made the CI pipeline a required status check, so a pull request can't merge unless lint and tests pass."
