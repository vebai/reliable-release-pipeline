# Chapter 3 — Build Once and Identify What You Built

[Repository overview](../../README.md) · [Reading map](../../docs/reading-map.md)

## Objective

Build a concrete image and save its identity.

## Before you begin

Chapter 2 passed; Docker running locally; confirm context and lab container names using the [local lab preflight](../../docs/local-lab.md#before-starting--check-your-location-and-tools).

**Where to run:** any shell commands below run in your Mac/Linux terminal at the repository root, not inside a container, on AWS or on GitHub's website.

## Work through the chapter

```bash
# Verify the local Docker engine is reachable.
./scripts/preflight.sh
# Build the first candidate once.
./scripts/build-local.sh good-v1
# Read the actual full image ID saved by the build.
IMAGE_V1="$(sed -n '1p' .lab/state/last-built)"
# Display the ID for your evidence record.
printf '%s\n' "$IMAGE_V1"
```
See [Step 1](../../docs/local-lab.md#step-1--build-the-first-image-good-v1).

## Expected outcome and verification

A full `sha256:...` local image ID, not a registry digest. Record the actual value, not an example. For a remote manifest digest, use the optional [GitHub lab](../../docs/github-actions.md).

## Stop or continue

If stopping after running containers, use the [cleanup procedure](../../docs/local-lab.md#step-9--stop-and-remove-the-lab-containers). Removing containers may require repeating deployment/verification before resuming; retain `.lab/` evidence.

[← Chapter 2](../../chapters/chapter-02-prove-change/README.md) · [Chapter 4 →](../../chapters/chapter-04-environment-controls/README.md)
