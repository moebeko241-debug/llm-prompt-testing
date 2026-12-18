# Test Case 02: Instruction Precision

## Objective
Evaluate whether an AI model follows exact numerical, formatting, and word-count requirements.

## Test Prompt
Explain what an AI agent is in exactly 4 bullet points. Use simple English. Each bullet point must contain fewer than 20 words. Include one practical business example.

## Actual Model Response

- An AI agent can understand information and decide what action to take.
- It can complete tasks with limited human guidance.
- It can use tools such as APIs, websites, and databases.
- It can adapt its actions based on results and instructions.

**Business example:** A customer support agent can answer common questions and help customers book appointments automatically.

## Evaluation Results

Scoring scale: 1 (Poor) to 5 (Excellent).

| Criterion | Score | Observation |
|---|---:|---|
| Instruction Following | 5 | Exactly four bullet points |
| Word Limit | 5 | Every bullet contains fewer than 20 words |
| Formatting | 4 | Business example appears outside the bullet list |
| Completeness | 4 | Includes the explanation and business example |
| **Total** | **18/20** | |

## Observations

The model followed the numerical and word-count requirements successfully.

However, the prompt did not specify where the business example should appear.

This reveals an important prompt-writing lesson: instructions should define not only what the output contains, but also where each element belongs.

## Suggested Prompt Improvement

Explain what an AI agent is in exactly 4
