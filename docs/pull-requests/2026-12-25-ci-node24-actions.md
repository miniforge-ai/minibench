<!--
  Title: Minibench
  Author: Christopher Lester (christopher@miniforge.ai)
  Copyright 2025-2026 Christopher Lester. Licensed under Apache 2.0.
-->

# ci: Move GitHub Actions to Node.js 24 releases

## Overview

GitHub retired Node.js 20 from its runners on 2026-09-23 and now runs Node.js 20 actions under Node.js 24
with a warning. This change moves each such action in this repository to a release built for Node.js 24.

## Changes in Detail

| Action | From | To |
|---|---|---|
| `DeLaGuardo/setup-clojure` | 13.0 | 13 |
| `actions/cache` | v4 | v6 |
| `actions/checkout` | v4 | v7 |

References pinned to a commit stay pinned to a commit. References to a tag stay on a tag.

## Testing Plan

1. Each target release declares `node24` in its `action.yml`, or is a composite action.
2. Each input these workflows pass exists in the target release's `action.yml`.
3. CI on this pull request runs the changed workflows that trigger on pull requests.

Every changed workflow runs on this pull request.
