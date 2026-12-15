# Multi-arch image

This fork only publishes a `linux/amd64` + `linux/arm64` build of the upstream
release tags (upstream ships amd64 only, oracle/oci-secrets-store-csi-driver-provider#29).

- Image: `ghcr.io/ramoncollazo/oci-secrets-store-csi-driver-provider:<upstream tag>`
- Source: upstream's own repository checked out at the release tag, built with upstream's `build/Dockerfile`, unmodified.
- `.github/workflows/multiarch-image.yaml` runs weekly and builds the latest upstream release when the tag lacks an arm64 image; `workflow_dispatch` takes a specific tag.
- Upstream's workflows are removed from this fork.
