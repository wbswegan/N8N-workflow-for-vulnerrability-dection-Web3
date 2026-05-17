# Suggested Prompt Checklist

This file provides public, high-level guidance for rebuilding the role prompts without publishing the original detailed prompts.

## 1. Preprocessing Agent

- Validate that the input is analyzable Solidity.
- Extract neutral metadata such as package name, files, contracts, functions, and approximate size.
- Do not make a vulnerability decision at this stage.
- Reject only empty, malformed, non-Solidity, or failed-download inputs.

## 2. Detector Agent

- Decide whether there is a concrete candidate vulnerability.
- Require source-level evidence and a plausible exploit path.
- Prefer specific affected files and functions over broad pattern matching.
- Avoid claims based only on naming, imports, comments, or missing context.

## 3. Reasoning Agent

- Produce multiple independent explanations for each candidate issue.
- Separate root cause, evidence, exploit path, and impact.
- Tie every explanation to concrete source behavior.
- Preserve uncertainty when the code does not fully support a claim.

## 4. Ranker Agent

- Compare candidate explanations using evidence strength, exploitability, clarity, and false-positive risk.
- Prefer explanations that survive package-level context review.
- Return an ordered list rather than a single unsupported judgment.

## 5. Critic Agent

- Challenge the strongest explanation before final acceptance.
- Reject speculative, weakly supported, or contradicted findings.
- Confirm that the stated impact follows from the cited evidence.
- Accept only technically sound findings suitable for final export.

## 6. Output Discipline

- Use a fixed JSON schema for every stage.
- Keep field names stable across runs.
- Separate `vulnerable`, `clean`, and `skipped` outcomes.
- Include evidence, affected files/functions, reasoning, and final review status in exported rows.

## 7. Practical Advice

- Start conservative, then relax only after measuring false positives.
- Keep prompts role-specific instead of merging all responsibilities into one long instruction.
- Test prompts against both benign controls and risky samples.
- Version prompts together with model settings and evaluation results.
