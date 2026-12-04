# .github
## Reusable workflows

### `build-image.yml`

Builds a repo's `Dockerfile` and pushes it to `ghcr.io/<owner>/<repo>-mcp`, tagged with the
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

Inputs (all optional):

| Input | Default | Meaning |
|---|---|---|
| `image` | `<repo>-mcp` | Image name under `ghcr.io/<owner>/` (lowercased) |
| `context` | `.` | Build context directory |
| `ref` | the triggering commit | Commit, branch or tag to build. A full 40-char sha, a branch or a tag is checked out as given; an abbreviated sha (7-39 hex chars) is first resolved to the full sha through the GitHub API, since a depth-1 checkout cannot resolve it. An unknown or ambiguous short sha fails the run. **A rebuild is pushed as `:rebuild-<full sha>` and `:<short sha>`, not `:<full sha>`**, so Kargo ignores it (see below). |
| `promotable` | `false` | With `ref` set, also push `:<full sha>`. **Dangerous:** see below. No effect without `ref`. |
| `free-disk` | `false` | Remove preinstalled toolchains before building (~2 min). Set `true` only for very large images (ERF) |

**Rebuilding an old commit and Kargo.** The k3s-deploy Kargo Warehouses select the *newest build*
whose tag is a 40-char sha, and most Stages auto-promote. A rebuild of an older commit (for
example the one `deployed.txt` names, to check parity) pushed as `:<full sha>` would become the
newest Freight and be rolled out over whatever newer commit the cluster runs. That is why `ref`
builds get the `rebuild-` tag by default. Pull `:rebuild-<full sha>` or `:<short sha>` for parity
checks. Set `promotable: true` only to seed a Stage whose auto-promotion is off; to roll back,
promote the older Freight in Kargo instead of rebuilding.
