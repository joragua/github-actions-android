# Conventional Commits GitHub Actions Workflow

This folder includes a GitHub Actions workflow that **validates commit messages** following the Conventional Commits specification (https://www.conventionalcommits.org/en/v1.0.0/) on every pull request.

## 📄 Workflow File

The workflow file must be located at:

```
.github/workflows/conventional-commits.yml
```

## 🚀 What It Does

This workflow:

1. Runs on `pull_request` events when a PR is **opened, reopened, or synchronized**.
2. Checks out the repository with a limited commit history (`fetch-depth: 25`)
3. Validates all commit messages in the pull request using the Conventional Commits validator action: `webiny/action-conventional-commits@v1.4.2`
