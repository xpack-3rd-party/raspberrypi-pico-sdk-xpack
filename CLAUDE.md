# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Third-party content

This package republishes the Raspberry Pi Pico SDK, third-party content
by Raspberry Pi, as an xPack. The content is not maintained here; a
local change makes the next update from upstream harder.

## Reviews

**Code reviews, consistency checks, design reviews, and Doxygen
reviews normally make no sense for this package.**

Do not run or propose them. When the user asks for one, say that it
normally makes no sense here, and proceed only after the user confirms;
then limit the scope to the files added by the xPack (listed below),
report no findings against the third-party files, and state the
exclusion in the report. Do not reformat, rename, restyle, or document
the third-party files.

Third-party, never reviewed:

- `src/`, `cmake/`, `tools/`, `test/`, `bazel/`, `docs/`, and the other
  files of the SDK

Added by the xPack:

- `package.json`, `maintenance/docs/README-MAINTAINER.md`, and
  `CHANGELOG-XPACK.md`
