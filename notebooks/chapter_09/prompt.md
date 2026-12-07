# Chapter 9 judge prompts

These are the LLM-as-a-judge prompts from Chapter 9, saved as files so you can version them, diff them, and load them in code.

| File | What it is | Where it appears in the chapter |
|---|---|---|
| `pairwise_comparison.yaml` | Compares two responses on accuracy, relevance, and clarity | 9.5.1, "Simple prompt example" |
| `recommender_judge_v1.yaml` | First attempt at judging a movie recommender (intentionally weak) | "Version 1: Initial prompt" |
| `recommender_judge_v2.yaml` | Adds criteria, a 1-5 scale, and JSON output | "Version 2: Structured and calibrated prompt" |
| `recommender_judge_v3.yaml` | Adds gold examples for calibration | "Version 3: Calibrated prompt with gold examples" |

## What's in each file

- `system` and `user`: the two parts of the prompt the judge receives.
- `variables`: the placeholders you fill in, written as `{{variable_name}}`.
- `version`, `changes_from_previous`, `known_issues`: notes so you can see how the prompt evolved and why.

