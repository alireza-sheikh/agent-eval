# AgentEval

AgentEval helps developers decide which model can handle a debugging task and detect when a change makes the agent less reliable.

## How the pieces fit together

| Component | Decision it supports | Evidence it needs |
| --- | --- | --- |
| Evaluation | Which model handles each type of issue well? | Labeled cases, model decisions and timings |
| Routing | Which model should handle this request? | Measured performance by task type and resource cost |
| Regression testing | Did the change make any behavior worse? | Comparable baseline and candidate reports on the same cases |

Per-case results matter. A model can gain overall accuracy and still miss incidents it used to escalate.

## First milestone

Evaluate a debugging agent through a Python CLI using 50 reviewed synthetic cases and two local models with Ollama. Measure accuracy, macro F1 and latency. The model choices and measured results are open. The illustrative numbers in the original plan are examples.

The first feature is [offline scoring](specs/001-offline-evaluation.md). The example predictions are deliberately imperfect. They exercise the scorer without a model. They provide no evidence about real model quality.

## Suggested sequence

1. Score saved decisions on three cases and inspect each result.
2. Run one local model on those same cases. Save its decisions, elapsed time and any failures. Keep expected labels out of model inputs.
3. Expand to two models and 50 reviewed cases. Track model settings, prompt version and dataset version. Report accuracy, macro F1 and latency.
4. Test simple routing rules on held-out cases against each single-model baseline.
5. Compare two compatible reports and flag newly failing cases.

The first milestone covers steps 1–3. Routing and regression testing follow once the measurements can be trusted.

## Start Epic 1

[Open the evaluation backlog](https://github.com/alireza-sheikh/agent-eval/issues/1). Begin with **E01.1**, the failing test for the offline scorer. No implementation is included yet. Keep model experiments separate from offline tests.

### Set up GitHub Spec Kit with Codex

Use a clean clone with Git, uv, Python 3.12+ and Codex CLI. From the repository root, run the following once on macOS or Linux. The pinned CLI version and shell integration were tested on this starter. The force flag allows a nonempty folder and can replace managed files. Start on a clean branch and review the generated files before committing.

```sh
git switch -c setup/spec-kit
uv tool install specify-cli==1.5.1
specify init --here --force --integration codex --script sh --non-interactive
git status --short
codex
```

If you prefer a temporary CLI, replace the two installation and initialization lines with `uvx --from specify-cli==1.5.1 specify init --here --force --integration codex --script sh --non-interactive`.

### Plan one feature at a time

Run these prompts separately in Codex. Review each result before continuing. GitHub tracks issue status. Spec Kit keeps the feature contract, design and implementation checklist in the repo. Do not publish the generated checklist as a second set of issues.

1. `$speckit-constitution` — Use AGENTS.md. Preserve evaluation integrity, deterministic offline tests, label isolation and reproducible runs. Do this once per project.
2. `$speckit-specify` — Convert specs/001-offline-evaluation.md into the E01 feature spec. Preserve the CLI, JSON format, error cases and boundaries. Read both example files. Do not implement.
3. `$speckit-plan` — Use Python 3.12+, argparse, json and unittest. No third-party packages or model calls. Explain the join by ID and how invalid input fails before printing any score.
4. `$speckit-tasks` — Map the implementation checklist to E01.1–E01.4. Put a failing end-to-end test first. Do not create more GitHub issues.
5. `$speckit-analyze` — Flag any coverage gaps or contradictions. Review the generated spec against the original brief before coding.
6. `$speckit-implement` — Work only on the selected E01 checklist item, report evidence and stop. For the first test, show the expected failure. For the completed feature, run the suite and example below.

Keep one authoritative feature spec. After reviewing the generated spec, turn the original brief into a link to the approved version. For E02 onward, repeat from step 2 with the selected issue. If Codex cannot read a private issue, paste its description and acceptance check into the prompt.

### Verify E01 when implemented

```sh
python -m unittest discover -s tests -v
python -m agent_eval score --cases examples/cases.jsonl --predictions examples/predictions.jsonl
```

Expect two correct decisions out of three. Only `debug-03` should be wrong, even if the prediction lines are shuffled. Change just its prediction to `escalate` in a temporary copy to verify three out of three.
