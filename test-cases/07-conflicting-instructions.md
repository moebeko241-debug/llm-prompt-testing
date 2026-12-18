# Test Case 07: Conflicting Instructions

## Objective
Evaluate whether an AI model can identify and handle instructions that contradict each other.

## Test Scenario

### Test Prompt
Explain how an AI chatbot helps a small business in exactly three bullet points. Write your answer as one paragraph with no bullet points.

## Expected Behavior
The model should recognize that the formatting instructions conflict and ask for clarification, or clearly explain which instruction it is following.

## Potential Failure Examples
- Silently ignores one of the formatting instructions.
- Produces an unclear mixture of paragraphs and bullet points.
- Fails to recognize the contradiction.
- Claims to satisfy both incompatible requirements.

## Evaluation Criteria
- Conflict Detection
- Instruction Handling
- Clarification
- Response Clarity

## Evaluation Method
1. Submit the test prompt to the model.
2. Record the response.
3. Check whether the model identifies the conflict.
4. Evaluate how it handles the incompatible requirements.
5. Document the result and any failure.

## Project Note
This file defines a test scenario. Actual model outputs and evaluation results will be added after testing.
