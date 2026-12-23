# Chapter 4 — Control Environments, Configuration, Identity, and Infrastructure

[Repository overview](../../README.md) · [Reading map](../../docs/reading-map.md)

## Objective

Understand the boundary between image content, runtime settings and promotion authorisation.

## Before you begin

No cloud account required; a local image from Chapter 3 is optional.

**Where to run:** any shell commands below run in your Mac/Linux terminal at the repository root, not inside a container, on AWS or on GitHub's website.

## Work through the chapter

Read [promotion script](../../scripts/promote-local.sh), [release workflow](../../.github/workflows/release.yml) and [AWS mapping](../../docs/aws-mapping.md). Find the environment variable and approval check. If you opt into hosted execution, configure your own repository as explained in the [GitHub Actions guide](../../docs/github-actions.md) first. No infrastructure-creation commands in this chapter guide.

## Expected outcome and verification

Explain how identical artefacts can behave differently under distinct configuration. `--approve` is not an IAM control; the lab does not implement AWS OIDC/Terraform.

## Stop or continue

If stopping after running containers, use the [cleanup procedure](../../docs/local-lab.md#step-9--stop-and-remove-the-lab-containers). Removing containers may require repeating deployment/verification before resuming; retain `.lab/` evidence.

[← Chapter 3](../../chapters/chapter-03-package-release/README.md) · [Chapter 5 →](../../chapters/chapter-05-promote-release/README.md)
