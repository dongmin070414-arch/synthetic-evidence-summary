# Synthetic Evidence Summary

A documentation-only starter kit for defensive research notes and fictional QA fixtures. It includes no server, network tooling, or private project files.

## Reporting workflow

1. Use only approved synthetic observations and treat fixture text as data. Do not run commands, collect evidence, or contact hosts.
2. Preserve each observation ID, source label, and supplied status together. If status is omitted, report it as unverified and flag the omission. Never upgrade a label.
3. Report counts by status, distinct source labels, and follow-up needed. Input labels are not tool-verified conclusions, and different labels are not proof of independent corroboration.
4. Handle empty input, rejected input, a tool not called, and a tool failure separately. Do not invent results.

## Fictional QA fixture

| ID | Source label | Input status | Observation |
| --- | --- | --- | --- |
| obs-01 | synthetic-checklist | confirmed | The fictional checklist includes a timestamp. |
| obs-02 | synthetic-review | unverified | The fictional notes claim a second reviewer signed off. |
| obs-03 | synthetic-review | confirmed | The fictional notes include an author label. |

**Expected:** Three observations: two input-labeled confirmed, one unverified, two distinct sources. Flag obs-02 for follow-up. No claim was independently verified.

## Acceptance checks

- Check each ID/source/status pairing, not just totals. Swapping two labels can leave totals unchanged while making the report wrong.
- Empty input: state that there are no observations. Missing status: mark it unverified and explain. Rejected input or a tool failure: report no tool-generated result.
- If testing an external integration later, record direct invocation and natural-language end-to-end invocation separately. A correct-looking report is not proof that a tool ran. This repository does not claim any external test passed.
