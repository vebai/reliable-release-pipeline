# Chapter 2 — Prove Every Change

[Repository overview](../../README.md) · [Reading map](../../docs/reading-map.md)

## Objective

Run tests and interpret a pass or failure before packaging.

## Before you begin

Complete [first-time setup](../../docs/first-steps.md); Python available on your workstation.

**Where to run:** any shell commands below run in your Mac/Linux terminal at the repository root, not inside a container, on AWS or on GitHub's website.

## Work through the chapter

```bash
# Run the application tests and display their results.
./scripts/test.sh
# Run the complete offline repository suite (including evidence tests and syntax checks).
./scripts/validate-repo.sh
```
Inspect [CI configuration](../../.github/workflows/ci.yml) and [application tests](../../app/test_shop_api.py).

## Expected outcome and verification

Five application tests and seven evidence/journal tests pass; `PASS - offline repository checks`. An intentional HTTP 500 in a passing test is expected. Stop on any real failure; see [troubleshooting](../../docs/troubleshooting.md).

## Stop or continue

If stopping after running containers, use the [cleanup procedure](../../docs/local-lab.md#step-9--stop-and-remove-the-lab-containers). Removing containers may require repeating deployment/verification before resuming; retain `.lab/` evidence.

[← Chapter 1](../../chapters/chapter-01-release-system/README.md) · [Chapter 3 →](../../chapters/chapter-03-package-release/README.md)
