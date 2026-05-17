# N8N Workflow for Smart Contract Vulnerability Detection

This repository contains a public-release version of an n8n multi-agent workflow for package-level Solidity vulnerability detection.

The workflow keeps the orchestration logic, node layout, parsers, and reporting pipeline, while intentionally removing:

- API credential references
- private or production dataset URLs
- detailed role prompts used in the original experiment

The public workflow is available at:

- [`workflows/smart-contract-vulnerability-detection.public.json`](workflows/smart-contract-vulnerability-detection.public.json)

## Workflow Overview

The workflow processes contract packages through staged verification:

1. Dataset loading and package expansion
2. Preprocessing and input validation
3. Candidate vulnerability detection
4. Evidence reasoning, ranking, and critic review
5. CSV / Markdown / JSON report export

![Conceptual workflow](assets/figures/conceptual-workflow.png)

## Implemented n8n Flow

![Implemented n8n workflow](assets/figures/implemented-workflow.png)

## Evaluation Snapshot

The project report found that the full staged workflow produced the strongest overall result among the tested workflow variants, with the full configuration outperforming reduced ablations on F1-score, recall, precision, and accuracy.

![RQ2 ablation study](assets/figures/ablation-study.png)

## Repository Contents

- `workflows/`: sanitized public n8n workflow export
- `docs/prompt-guidelines.md`: suggested prompt checklist for recreating role-specific prompts
- `docs/test-datasets.md`: public benchmark and test dataset links
- `assets/figures/`: report figures reused in this README

## Import Into n8n

1. Open n8n.
2. Create a new workflow or open the workflow import menu.
3. Import `workflows/smart-contract-vulnerability-detection.public.json`.
4. Reconnect your own LLM credentials.
5. Replace `<DATASET_URL>` and `<LOCAL_OUTPUT_DIR>` placeholders with your own values.
6. Use `docs/prompt-guidelines.md` to recreate role prompts that fit your own model and policy.

## Public Release Notes

- The exported workflow is intentionally not a drop-in production copy.
- Dataset URLs are placeholders by design.
- Prompt text is reduced to guidance placeholders by design.
- Credential bindings were removed before publication.
- Local export paths were replaced with neutral placeholders.

## Test Data

See [`docs/test-datasets.md`](docs/test-datasets.md) for public benchmark sources used for testing and reproduction.
