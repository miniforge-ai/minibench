<!--
  Title: Minibench
  Author: Christopher Lester (christopher@miniforge.ai)
  Copyright 2025-2026 Christopher Lester. Licensed under Apache 2.0.
-->

# ci: Pin setup-clojure to the 13.8.0 commit

## Overview

`DeLaGuardo/setup-clojure@13` is a tag its owner can move, so the code CI runs could change without a commit
here. This change pins the action to the commit of release 13.8.0.

## Changes in Detail

The one use of `DeLaGuardo/setup-clojure` in `.github/workflows` now names commit
`904f30e4c15ed93873427f018aac3de830a2f04a`, with the release number in a comment. Inputs do not change.

## Testing Plan

1. The 13.8.0 tag resolves to the pinned commit, and its `action.yml` declares `node24`.
2. No `setup-clojure` reference to a tag remains under `.github`.
3. CI on this pull request runs the pinned action.
