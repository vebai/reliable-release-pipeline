# Use your own GitHub repository for the optional hosted lab

The [author's public companion repository](https://github.com/vebai/reliable-release-pipeline) already exists. **No GitHub account is needed for local Docker work.** To run the hosted release lab, use a repository you own or are authorised to administer; do not push changes to the author's repository.

## 1. Prepare your own copy

On GitHub, fork the companion repository into your account (or use your organisation's approved repository-copy process). A public repository and a GHCR package have separate visibility and permissions. Review Actions and storage usage before enabling workflows.

From your **own workstation terminal**, clone the HTTPS or SSH URL copied from **your fork**:

```bash
# Replace the URL with the exact URL of your own fork.
git clone https://github.com/YOUR-ACCOUNT/reliable-release-pipeline.git
# Enter the clone.
cd reliable-release-pipeline
# Confirm origin points to the fork, not the author's repository.
git remote -v
# Check the local files and automated tests first.
./scripts/validate-repo.sh
```

Expected: your fork is the push destination and the offline validation passes. Do not continue if the owner is wrong.

## 2. Prepare changes safely

Keep application files, scripts, tests, workflows, guides and evidence templates. Never publish `.lab/`, secrets, credentials, local logs, Docker archives or machine-specific configuration.

```bash
# Review tracked/untracked changes before staging any intentional edit.
git status --short
# Inspect any staged changes before committing.
git diff --cached
```

If you make edits, stage only intended files and review them before committing and pushing to your own branch. Use supported Git authentication; never store tokens in the repository or bypass protected branches.

## 3. Run the hosted exercise deliberately

Follow the [GitHub Actions lab guide](github-actions.md) to configure environment protection and GHCR access on **your** repository. A workflow file is not evidence of a successful run. Inspect actual CI results, then run the manual lab only after checking usage and permissions. Capture the real registry digest and final record. The hosted lab uses temporary runners, not AWS or real production infrastructure.
