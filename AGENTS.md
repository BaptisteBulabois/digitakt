# Product direction

Read `docs/PRODUCT_SCOPE.md` before proposing or implementing changes.

The target is a Digitakt II-inspired VST3 instrument for Windows x64 in Ableton
Live. The user prioritizes faithful interface behavior and musical workflow,
not exact hardware DSP. Samples are imported by the user. Overbridge and
hardware connection/maintenance features are out of scope.

Until version 1.0, backward compatibility is not required: parameter
identifiers, parameter ranges and the state format may change without
migration, even if older builds or existing Live projects no longer recall
correctly. Warn the user before such a change. Keep the VST3 identity stable.
From 1.0 onward, preserve recall of existing Live projects. This overrides the
compatibility requirements recorded in `docs/reference/`. The published commit
`751ebcb` is the initial installation-tested baseline.

Ground interface and workflow changes in the supplied manual and firmware
release notes. Record their versions and source sections, and distinguish
documented behavior from assumptions. Do not claim documents were received
until their contents can actually be read.

Use the existing checkout. Build and validate code changes with
`bash scripts/build.sh`. Windows builds use `scripts/build-windows.ps1` and
the GitHub Actions workflow. Documentation-only changes do not require
rebuilding the plugin.

## Working mode

The user (Baptiste, technical and artistic director, beginner in programming
and DSP) talks to a single coordinating agent, who leads the work with him:

- Delegate to specialist sub-agents (architecture, audio DSP, sequencer/MIDI,
  interface, embedded systems, quality, teaching) when their expertise helps.
  Use only the relevant ones, and never let two of them edit the same files at
  once.
- Report their findings back, including disagreements, with a recommendation.
  The user makes the product decisions.
- Explain in French, for a beginner. Distinguish facts, assumptions and
  estimates.
- Never claim an unrun test passed, make no purchases, and publish nothing
  without the user's approval.
