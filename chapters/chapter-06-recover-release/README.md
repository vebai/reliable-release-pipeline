# Chapter 6 — Recover from Failed Releases

[Repository overview](../../README.md) · [Reading map](../../docs/reading-map.md)

## Objective

Detect a controlled failure, preserve it and recover to the previous verified version.

## Before you begin

Chapter 5 completed with `good-v1` verified in production; same local Docker context. Do not run against a real service.

**Where to run:** any shell commands below run in your Mac/Linux terminal at the repository root, not inside a container, on AWS or on GitHub's website.

## Work through the chapter

Follow [Steps 4–7](../../docs/local-lab.md#step-4--build-a-second-candidate-candidate-v2), including saving `IMAGE_V1` from `production.verified`, building `candidate-v2`, and verifying that candidate in staging. Only then run:

```bash
# Deliberately configure the verified candidate to fail health in the production lab.
./scripts/promote-local.sh production "$IMAGE_V2" --approve --simulate-broken
# Expected failure: verify the deployed candidate separately.
./scripts/verify-release.sh production "$IMAGE_V2"
# Inspect the unhealthy container before changing it.
docker logs rrp-production
# Check the previously verified image remains available locally.
docker image inspect "$IMAGE_V1" --format '{{.Id}}'
```
After reviewing the failure and confirming the stateless example is compatible, run separately:

```bash
# Preserve failure logs, restore the previous verified image, re-check the endpoints.
./scripts/rollback-local.sh production --compatible
```

## Expected outcome and verification

The candidate health check returns HTTP 500 and verification fails. Recovery ends with `ROLLBACK VERIFIED` for `good-v1`; absence of that marker means recovery is not proven. See [failure scenarios](../../docs/failure-scenarios.md).

## Stop or continue

If stopping after running containers, use the [cleanup procedure](../../docs/local-lab.md#step-9--stop-and-remove-the-lab-containers). Removing containers may require repeating deployment/verification before resuming; retain `.lab/` evidence.

[← Chapter 5](../../chapters/chapter-05-promote-release/README.md) · [Chapter 7 →](../../chapters/chapter-07-improve-flow/README.md)
