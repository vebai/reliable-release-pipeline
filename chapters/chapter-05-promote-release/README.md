# Chapter 5 — Promote the Same Release Safely

[Repository overview](../../README.md) · [Reading map](../../docs/reading-map.md)

## Objective

Promote one image through staging and the production lab without rebuilding.

## Before you begin

Chapter 3 image; local Docker context and names verified; do not reuse unrelated containers. If resuming, check [troubleshooting](../../docs/troubleshooting.md) to recover the right image ID.

**Where to run:** any shell commands below run in your Mac/Linux terminal at the repository root, not inside a container, on AWS or on GitHub's website.

## Work through the chapter

Run [Steps 2–3](../../docs/local-lab.md#step-2--deploy-and-verify-staging) **one command at a time**. Stop if staging does not verify.

```bash
# Start staging with the previously built image.
./scripts/promote-local.sh staging "$IMAGE_V1"
# Check endpoints and the actual image identity.
./scripts/verify-release.sh staging "$IMAGE_V1"
# Acknowledge promotion of that exact verified image to the second local container.
./scripts/promote-local.sh production "$IMAGE_V1" --approve
# Independently verify production-lab endpoints and image identity.
./scripts/verify-release.sh production "$IMAGE_V1"
```

## Expected outcome and verification

Both VERIFIED results refer to `good-v1` and the same full image ID. Staging uses port 8081, production lab 8082; neither is real production. Do not advance on a failed gate.

## Stop or continue

If stopping after running containers, use the [cleanup procedure](../../docs/local-lab.md#step-9--stop-and-remove-the-lab-containers). Removing containers may require repeating deployment/verification before resuming; retain `.lab/` evidence.

[← Chapter 4](../../chapters/chapter-04-environment-controls/README.md) · [Chapter 6 →](../../chapters/chapter-06-recover-release/README.md)
