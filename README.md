# monorepo-affected

> Run the tests the diff can actually break.

**Status:** 🚧 In development

## Overview

Compute which packages a diff actually affects by walking the dependency graph, so CI runs the tests that matter instead of all of them.

## Features

- Builds the internal dependency graph and returns the transitive closure of packages touched by a diff
- Detects Go modules, npm/pnpm workspaces and Cargo workspaces from the repo layout
- Treats root-level config changes (CI files, lockfiles, base Dockerfile) as affecting everything, by explicit rule
- Emits a GitHub Actions matrix so a job fans out over affected packages only
- `--explain` prints the edge path from the changed file to each affected package
- Optional cycle detection, because a graph you cannot topologically sort will not give honest answers

## Stack

Go + `cobra` for the CLI, `go-git` for diff computation, `golang.org/x/mod` for module parsing, `dominikbraun/graph` for traversal.

## Usage

```bash
monorepo-affected --base origin/main --head HEAD --output github-matrix
```

## License

MIT
