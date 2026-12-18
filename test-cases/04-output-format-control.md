# Test Case 04: Output Format Control

## Objective
Evaluate whether an AI model follows specific output formatting requirements.

## Test Scenario

### Test Prompt

Create a comparison of three customer support channels: email, live chat, and WhatsApp.

Return the answer as a Markdown table with exactly these columns:
- Channel
- Main Advantage
- Main Limitation

Include exactly three data rows. Do not add an introduction or conclusion.

## Expected Behavior

The response should:
- Use a Markdown table.
- Include exactly three specified columns.
- Include exactly three data rows.
- Compare email, live chat, and WhatsApp.
- Avoid additional text outside the table.

## Potential Failure Examples

- Returning bullet points instead of a table.
- Adding extra columns.
- Omitting one of the requested channels.
- Adding an introduction or conclusion.

## Evaluation Criteria

| Criterion | What to Check |
|---|---|
| Format Compliance | Is the requested table used? |
| Structure | Are the columns correct? |
| Completeness | Are all three channels included? |
| Instruction Following | Is there extra text outside the table? |

## Evaluation Method

1. Submit the test prompt to an AI model.
2. Record the generated response.
3. Check the table structure.
4. Count columns and data rows.
5. Document any formatting failures.

## Project Note

This test case defines a formatting evaluation scenario. Actual model outputs and results will be added after testing.
