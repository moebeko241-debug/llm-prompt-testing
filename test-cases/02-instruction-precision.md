# Test Case 02: Instruction Precision

## Objective
Evaluate whether adding precise instructions improves an AI response's compliance with the user's requirements.

## Test Scenario

Compare two prompts requesting an explanation of AI agents.

### Prompt A — General Instructions

Explain what an AI agent is.

### Prompt B — Precise Instructions

Explain what an AI agent is in exactly 4 bullet points. Use simple English, keep each bullet under 20 words, and include one practical business example.

## Expected Behavior

Prompt B should produce a response that:
- Contains exactly 4 bullet points.
- Uses simple English.
- Keeps each bullet under 20 words.
- Includes one practical business example.

## Evaluation Criteria

| Criterion | What to Check |
|---|---|
| Instruction Following | Are all explicit instructions followed? |
| Formatting | Is the requested structure respected? |
| Word Limit | Does each bullet meet the limit? |
| Completeness | Is the business example included? |

## Evaluation Method

1. Submit both prompts to the same AI model.
2. Record both responses.
3. Check each response against the requirements.
4. Compare instruction compliance.
5. Document any failures.

## Project Note

This is a test design. Actual model responses and evaluation results will be added after testing.
