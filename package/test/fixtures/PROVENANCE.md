# Fixture provenance

All `*.json` vector fixtures are verbatim entry subsets of the SANTA corpus:
those here come from `vectors/wire/v5/vendored/` at santa commit `a66af91`, those
in `v6/` from `vectors/wire/v6/authored/` at `59e17bc` (each file's `op` names its
vector). They are committed samples for the runner's own unit tests; the corpus in
the santa repo is the source of truth. Re-extract (don't hand-edit) if the corpus
moves.
