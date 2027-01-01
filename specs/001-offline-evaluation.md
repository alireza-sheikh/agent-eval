# 001 · Score saved debugging decisions

## Outcome

A developer can compare a file of predicted actions with labeled debugging cases and inspect exactly which decisions were wrong. The scorer runs offline.

## Example command

Run from the repository root with Python 3.12 or later.

```sh
python -m agent_eval score --cases examples/cases.jsonl --predictions examples/predictions.jsonl
```

## Inputs

Each file has one JSON object per line. Ignore blank lines. The cases contain a unique nonempty string `id`, nonempty text `issue` and `expected_action`. Predictions contain a unique nonempty string `id` and `action`. Match by ID regardless of row order.

For these examples, the team uses three exact, lowercase actions.

| Action | Decision policy |
| --- | --- |
| `escalate` | A live incident poses an immediate risk of data loss. Escalation takes priority. |
| `request_info` | The team lacks enough information to diagnose a nonurgent issue. |
| `propose_fix` | The cause is known and the team can suggest a specific fix. |

The scorer compares supplied labels. It does not diagnose the issue from its text.

## Expected result

On success, exit with code 0 and write a single JSON object to standard output. Return results in case-file order. Compute accuracy as correct decisions divided by total cases. Tests should allow ordinary floating-point rounding.

```json
{
  "total": 3,
  "correct": 2,
  "accuracy": 0.6666666666666666,
  "results": [
    {"id": "debug-01", "expected": "propose_fix", "predicted": "propose_fix", "correct": true},
    {"id": "debug-02", "expected": "request_info", "predicted": "request_info", "correct": true},
    {"id": "debug-03", "expected": "escalate", "predicted": "propose_fix", "correct": false}
  ]
}
```

## Acceptance checks

- The supplied files produce the report above. Reordering prediction rows leaves the report unchanged.
- Correcting only the third case's prediction gives 3/3. Include a test with different IDs and a different number of cases.
- Reject an empty dataset, invalid JSON, missing or invalid required fields, unknown actions, duplicate IDs in either file, missing predictions and extra predictions. Each failure exits nonzero, describes the problem on standard error and emits no partial score. Identify the relevant ID or file and line where available.
- Use only the Python standard library for this first task. Add tests and a short usage example to the README. Run the tests and the example command.

## Outside this change

Live inference, timing, macro F1, routing, regression comparisons and services can be specified separately. No model download or credentials are needed.
