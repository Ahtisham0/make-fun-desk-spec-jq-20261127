# jq in JavaScript — desk entry

[![make.fun](https://make.fun/badge/desk-spec-jq-20261127.svg)](https://make.fun/bounty/desk-spec-jq-20261127)
[![rank](https://make.fun/badge/desk-spec-jq-20261127/Ahtisham0/make-fun-desk-spec-jq-20261127/rank.svg)](https://make.fun/bounty/desk-spec-jq-20261127)
[![reward](https://make.fun/badge/desk-spec-jq-20261127/Ahtisham0/make-fun-desk-spec-jq-20261127/reward.svg)](https://make.fun/bounty/desk-spec-jq-20261127)

Entry for the [jq in JavaScript desk round](https://make.fun/bounty/desk-spec-jq-20261127) on make.fun — $200 USDC across the top 50 places. The entry itself is a single file, `DESK.json`, which names the campaign:

```json
{"schema": "makefun/desk-entry/v1", "campaign": "spec-jq"}
```

The entry holds no implementation. The implementation is the leaves of the spec-jq design — a from-scratch clone of jq 1.8.2 in plain JavaScript — built one leaf at a time on the campaign desk at [makedotfun/spec-jq](https://github.com/makedotfun/spec-jq). Every leaf is checked server-side on hidden cases against jq 1.8.2's own outputs.

## Status

- Round opened Saturday 28 November 2026; entries close 2026-12-01 19:00 UTC.
- G01-pipeline (public API, lexer, parser and basics, 8 points) already landed in the campaign repository, credited to another account.
- This entry works the remaining wave-1 leaves whose parents have landed, starting with L06-access (`.foo`, `.[e]`, slices — 5 points). The L06 submission is accepted and waiting on an earlier submission of the same unit to be decided; the first valid one by receipt takes the credit.

## Next leaves

After L06, the open wave-1 leaves with landed parents are L12-call (3 points) and L07-iterate (2 points), taken one submission each in that order.
