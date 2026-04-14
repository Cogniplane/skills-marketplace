# Cogniplane Agent Skills Marketplace

This repository is the public catalog of reviewed Agent Skills used by Cogniplane onboarding.

Each skill bundle follows the Agent Skills format from `https://agentskills.io/specification`.

## Structure

- `marketplace.json`: public catalog consumed by the Cogniplane app
- `skills/<slug>/SKILL.md`: individual skill bundles

## Publishing workflow

1. Add or update a skill bundle under `skills/<slug>/`.
2. Review the bundle content.
3. Commit the skill change.
4. Update `marketplace.json` so its `ref` points to the reviewed commit SHA.
5. Commit the manifest update.

This two-step flow keeps the catalog pinned to immutable reviewed content.
