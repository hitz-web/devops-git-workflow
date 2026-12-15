# Git Workflow Documentation

## Branch purpose
- `main`: contains the stable project version.
- `dev`: combines reviewed work before release.
- `feature/update-project-page`: contains one focused project change.

## Workflow
1. Create and publish the `dev` branch from `main`.
2. Create a feature branch from `dev`.
3. Make a focused change and commit it.
4. Push the feature branch to GitHub.
5. Open a Pull Request from the feature branch into `dev`.
6. Review and merge the Pull Request.
7. Open a Pull Request from `dev` into `main`.
8. Review and merge the release changes.
9. Create and push the `v1.0` Git tag.

## Useful commands
```bash
git status
git branch
git switch dev
git switch -c feature/update-project-page
git add .
git commit -m "Add project page"
git push -u origin feature/update-project-page
git log --oneline --graph --all
git tag
```

## Merge conflict handling
1. Run `git status` to identify conflicted files.
2. Open each conflicted file and choose the correct content.
3. Remove conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`).
4. Stage the resolved files with `git add`.
5. Complete the merge with `git commit` if Git has not completed it automatically.
6. Run the project checks and inspect `git status`.
