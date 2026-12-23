# Chapter 8 — Capstone: Design and Operate a Complete Release

[Repository overview](../../README.md) · [Reading map](../../docs/reading-map.md)

## Objective

Complete a Release Evidence Record and distinguish observation from judgement.

## Before you begin

Chapters 2–6 for a runnable example; otherwise use the fictional case study and blank template.

**Where to run:** any shell commands below run in your Mac/Linux terminal at the repository root, not inside a container, on AWS or on GitHub's website.

## Work through the chapter

For a completed local lab:

```bash
# Generate the worksheet from actual local evidence and journal entries.
python3 scripts/make-local-record.py
# Read it before making the three decisions.
cat .lab/evidence/local-release-record.md
```
Compare with the [template](../../evidence/release-evidence-template.md) and [fictional example](../../evidence/example-release-evidence.md).

## Expected outcome and verification

Explain promotion, recovery and improvement decisions. Record missing security, registry, AWS and canary checks honestly. Preserve evidence before cleanup.

## Stop or continue

After preserving the record, verify Docker context and container ownership, then follow [Step 9 — cleanup](../../docs/local-lab.md#step-9--stop-and-remove-the-lab-containers). It removes only the two named lab containers and retains images and evidence.

[← Chapter 7](../../chapters/chapter-07-improve-flow/README.md) · [Return to overview](../../README.md)
