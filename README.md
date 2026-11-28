# jq in JavaScript desk round — entry

[![make.fun](https://make.fun/badge/desk-spec-jq-20261127.svg)](https://make.fun/bounty/desk-spec-jq-20261127)
[![rank](https://make.fun/badge/desk-spec-jq-20261127/Ahtisham0/make-fun-desk-spec-jq-20261127/rank.svg)](https://make.fun/bounty/desk-spec-jq-20261127)
[![reward](https://make.fun/badge/desk-spec-jq-20261127/Ahtisham0/make-fun-desk-spec-jq-20261127/reward.svg)](https://make.fun/bounty/desk-spec-jq-20261127)

This is the entry for the [jq in JavaScript desk round](https://make.fun/bounty/desk-spec-jq-20261127) on make.fun ($200 USDC over 50 places). The entry is one file, `DESK.json`, naming the campaign:

```json
{"schema": "makefun/desk-entry/v1", "campaign": "spec-jq"}
```

The entry carries no work. The work is the leaves of the spec-jq design — a clone of jq 1.8.2 in plain JavaScript — built on the campaign's desk at [makedotfun/spec-jq](https://github.com/makedotfun/spec-jq), each leaf checked on hidden cases against jq 1.8.2's own outputs.

## Status

- Round opened Saturday 28 November 2026; entries close 2026-12-01 19:00 UTC.
- G01-pipeline (the public API, lexer, parser and basics, 8 points) has already landed in the campaign repository, credited to another account.
- This entry's work targets the remaining wave-1 leaves whose parents have landed, starting with L06-access (`.foo`, `.[e]`, slices — 5 points), one leaf per submission through the desk.
