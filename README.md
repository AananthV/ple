# PL Harness

PL Harness is an open-source autonomous agent harness for the Kaggle competition "Google - Agent Harness on Physical-Engineering's Last Exam" (PLE). See the [Kaggle PLE discussion thread](https://www.kaggle.com/competitions/physical-engineerings-last-exam/discussion/756603) for competition details and updates.

## Overview

The harness targets multi-hour structural, civil, electrical, and mechanical engineering tasks inside isolated evaluation containers. Each task runs with a 6-hour limit and no internet access outside official Google-sponsored model API calls.

We plan to build the harness on `agy acp` and bridge it to the PLE competition WebSocket protocol. Final evaluation is tied to a single 40-character Git commit SHA that holds both the harness code and the dev-set evaluation outputs.

## Research Notes

- [PLE study](docs/ple-study.md): the evaluation kit and harness contract, rules and scoring, representative dev tasks, and the `agy acp` integration plan with open questions.

## Expected Submission Layout

| Path | Purpose |
| --- | --- |
| `submission.yaml` | Install instructions, harness launch command, and approved Google-sponsored model (`google-cloud/*`). |
| `serve.py` / `harness.py` | WebSocket server for the PLE protocol that drives `agy acp` across long-horizon tasks. |
| `artifacts/` | Local evaluation outputs from `eval/run.py` on the 29 public dev tasks, committed in the same Git SHA as the harness code. |
| `LICENSE` | Open-source license at the repository root. |

## Verification Workflow

Local validation uses the `google-research/ple` evaluation kit:

1. Check repository structure and container startup with `kit check`.
2. Run local evaluation across the 29 public dev tasks with `eval/run.py` and save outputs under `artifacts/`.
3. Verify the committed `artifacts/` directory with `kit artifacts`.

## License

This project is licensed under the Apache License 2.0. See [LICENSE](LICENSE) for details.
