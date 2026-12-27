<!--
  Title: Minibench
  Author: Christopher Lester (christopher@miniforge.ai)
  Copyright 2025-2026 Christopher Lester. Licensed under Apache 2.0.
-->

# chore(standards): pin standards at 096af8d

## Overview

Moves the `standards/miniforge` submodule from `6b30759` to `096af8d`, the newest commit on
miniforge-standards `main`.

## Motivation

The pin was 50 merged changes behind. The workflow that announces a standards
change does not reach this repository yet, so nothing moved the pin.

## Changes in Detail

Only the submodule pointer moves. Between the two commits, 28 rule files
were added or changed, and none was removed or renamed. The full list is in the
[comparison](https://github.com/miniforge-ai/miniforge-standards/compare/6b30759...096af8d).

The pin adds these rules:

1. `foundations/ui-restraint`
2. `languages/ruby-rails`
3. `languages/ruby-stratified-files`
4. `languages/rust-stratified-modules`
5. `languages/swift-stratified-files`
6. `workflows/pr-merge-gate`

## Testing Plan

1. `096af8d` is on standards `main`.
2. Every path into `standards/miniforge` that this repository names and that exists
   at `6b30759` still exists at `096af8d`.
3. CI on this pull request. `bb pre-commit` did not run before
   the commit, because Babashka is not installed where the change was made.

## Deployment Plan

None beyond merge. A checkout picks up the new rules with
`git submodule update --init standards/miniforge`.

## Related Issues/PRs

miniforge-ai/miniforge-standards#133 and miniforge-ai/miniforge-standards#141
are the newest changes in this pin.

## Checklist

- [x] Pin is on standards `main`
- [x] No path this repository names was removed
