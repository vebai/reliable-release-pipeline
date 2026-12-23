# Chapter 7 — Improve Flow Without Weakening Evidence

[Repository overview](../../README.md) · [Reading map](../../docs/reading-map.md)

## Objective

Use observed failure to propose improvements without removing a gate.

## Before you begin

Read the [failure scenarios](../../docs/failure-scenarios.md); Chapter 6 observations useful but not essential.

**Where to run:** any shell commands below run in your Mac/Linux terminal at the repository root, not inside a container, on AWS or on GitHub's website.

## Work through the chapter

Review [validation criteria](../../docs/validation.md) and the [CI workflow](../../.github/workflows/ci.yml). Identify the first meaningful failure, a check that could catch it earlier, and evidence the improved check would produce. No extra deployment required.

## Expected outcome and verification

Explain what would improve feedback time while retaining the confidence floor. Do not treat skipped checks or an unmeasured performance claim as an improvement.

## Stop or continue

If stopping after running containers, use the [cleanup procedure](../../docs/local-lab.md#step-9--stop-and-remove-the-lab-containers). Removing containers may require repeating deployment/verification before resuming; retain `.lab/` evidence.

[← Chapter 6](../../chapters/chapter-06-recover-release/README.md) · [Chapter 8 →](../../chapters/chapter-08-capstone/README.md)
