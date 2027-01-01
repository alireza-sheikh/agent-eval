# Working on AgentEval

- Read the README for direction. Follow the feature spec or issue named in the request. Treat future roadmap items as background.
- Keep each change small enough to review as a single behavior. Choose simple Python code and follow existing project conventions.
- Keep expected actions and reviewer notes out of model inputs. Use synthetic data in public examples.
- Preserve evaluation integrity. Do not change labels, scoring rules or acceptance tests just to improve a score. Flag ambiguous policy decisions.
- Keep offline tests deterministic. Separate live model experiments from the default test run. Clearly distinguish example predictions from observed results.
- Run `python -m unittest discover -s tests -v` from the project root and the relevant example command after implementation. Confirm tests actually ran. Report failures and anything you could not verify.
- Review the diff before finishing. Summarize the behavior, the evidence and any unresolved decisions. Update usage documentation when a command changes.

## Reply style

- Lead with the outcome. Aim for 100 words or fewer for routine replies. Use up to three short bullets when helpful.
- Keep material context. State what changed and why, verification with actual results, and any risk, blocker or decision still needed. Omit empty sections.
- Skip recaps, step-by-step narration and full logs. Quote only the decisive error or result. Expand when requested or when brevity would hide a trade-off, failure or required action.
- This applies to chat replies only. Keep specs, tests and requested deliverables complete.
