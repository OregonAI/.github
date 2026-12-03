# .github
## Reusable workflows

### `build-image.yml`

Builds a repo's `Dockerfile` and pushes it to `ghcr.io/oregonai/<repo>-mcp`, tagged with the
full and short commit sha. It builds from a depth-1 checkout that keeps `.git`, the same as
platform-deploy's `deploy.sh`, because the corpus toolkit keys its search index on the commit.
The home k3s cluster's Kargo watches these tags.

Add this to a repo as `.github/workflows/image.yml`:

```yaml
name: image
on:
  push:
    branches: [main]
  workflow_dispatch:
permissions:
  contents: read
  packages: write
jobs:
  image:
    uses: OregonAI/.github/.github/workflows/build-image.yml@main
    # with:
    #   image: session-gateway      # when the name isn't <repo>-mcp
```
