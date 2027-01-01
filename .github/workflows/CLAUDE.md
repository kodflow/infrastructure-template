<!-- updated: 2026-02-19T15:10:00Z -->
# GitHub Actions Workflows

## Purpose

CI/CD automation for the devcontainer template. No build or test CI runs on pull requests (the
`post-commit` gate does): they go to
`develop`, and `main` only receives its promotion (kodflow/post-commit, version 2,
`.github/flow-policy.json`). `docker-images.yml` is disabled by hand since September 2026.

## Workflows

| File | Description |
|------|-------------|
| `docker-images.yml` | Build and push devcontainer images |

## docker-images.yml

- **Trigger**: Push to main, PRs, daily schedule (4AM UTC)
- **Registry**: ghcr.io
- **Tags**: latest, commit SHA
- **Platforms**: linux/amd64, linux/arm64
- **Cache busting**: Scheduled builds pass `CACHE_BUST_DYNAMIC=YYYY-MM-DD` to pull latest tool versions

## Conventions

- Use `ubuntu-latest` runners
- Cache Docker layers for speed
- Action SHAs pinned with version comments
- Use GITHUB_TOKEN for authentication
