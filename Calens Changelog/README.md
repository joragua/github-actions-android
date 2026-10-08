# Calens GitHub Actions Workflow

This folder includes a GitHub Actions workflow for running **Calens Changelog** automatically when a commit is pushed.

## 📄 Workflow File

The workflow file must be located at:

```
.github/workflows/calens.yml
```

## 🚀 What It Does

This workflow:

1. Runs on all `push` events.
2. Checks out the repository.
3. Runs Calens action to generate the changelog automatically.
4. Commits and pushes the generated changelog to the branch using the configured user.

## ⚙️ Configuration

It’s necessary to configure the user that will commit the changelog. If your account uses the email `devops@gmail.com` and the username `devops`, you need to update the workflow file as follow:

```yaml
- name: Commit files
  uses: GuillaumeFalourd/git-commit-push@v1.3
  with:
      email: devops@gmail.com
      name: devops
      commit_message: "docs: update calens changelog"
      access_token: ${{ secrets.GH_PAT }}
```

You’ll also need to create a `Personal Access Token` and add it to the repository settings. To do this, follow these steps:

1) Go to **Settings > Developer Settings > Personal access token > Tokens (classic)**.
2) Click **Generate token (classic)**.
3) Set the token expiration and scopes.
4) Generate the token.
5) Copy the token to your clipboard (it will only be shown once).
6) Open the repository you want to update with the generated token.
7) Go to **Settings > Secrets and variables > Actions > New repository secret**.
8) Enter the secret name (in this case,`GH_PAT` is used in the workflow file).
9) Paste the token generated.
10) Save the secret and that's it! ✅

> ⚠️ **Note:** Commits created by this step will not be verified commits (they won't carry GitHub's "Verified" badge) because they are made with a Personal Access Token rather than a GPG/SSH signing key. The `GuillaumeFalourd/git-commit-push` action does not provide any option to sign/verify the commit.
