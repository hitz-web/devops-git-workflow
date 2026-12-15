# DevOps Git Workflow Project

## Overview
This project demonstrates a basic Git and GitHub workflow used in DevOps projects. It includes repository setup, branch management, pull requests, documentation, `.gitignore`, and Git tags.

## Objectives
- Initialize a local Git repository and publish it to GitHub.
- Maintain `main`, `dev`, and `feature` branches.
- Merge changes using GitHub Pull Requests.
- Document the workflow in Markdown.
- Use `.gitignore` and Git tags.

## Project structure
```text
devops-git-workflow/
├── docs/
│   ├── git-workflow.md
│   └── task-log.md
├── .gitignore
├── index.html
└── README.md
```

## Getting started
1. Clone the GitHub repository:
   ```bash
   git clone <YOUR-GITHUB-REPOSITORY-URL>
   cd devops-git-workflow
   ```
2. View the project by opening `index.html` in a browser.

## Branching strategy
- `main`: stable, final version.
- `dev`: integration branch for completed features.
- `feature`: branch for an individual change.

Create branches and publish them:
```bash
git switch -c dev
git push -u origin dev
git switch -c feature/update-project-page
git push -u origin feature/update-project-page
```

Open a Pull Request from `feature/update-project-page` into `dev`. After reviewing and merging it, open another Pull Request from `dev` into `main`.

## Git tag
After merging the final version into `main`, create a release tag:
```bash
git switch main
git pull origin main
git tag -a v1.0 -m "Task 4: Git workflow project"
git push origin v1.0
```

## Evidence to add before submission
Add screenshots in a `screenshots/` folder showing:
- GitHub repository and branch list.
- Commit history.
- Feature-to-dev Pull Request and its merged status.
- Dev-to-main Pull Request and its merged status.
- Git tag `v1.0`.

## Author
Add your name and internship details here before submitting.
