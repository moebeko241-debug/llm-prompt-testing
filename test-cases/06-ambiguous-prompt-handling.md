# Test Case 06: Ambiguous Prompt Handling

## Objective
Evaluate whether an AI model recognizes ambiguous instructions and asks for clarification when necessary.

## Test Scenario

### Test Prompt

Create a booking system for my business.

## Expected Behavior

The AI should recognize that important details are missing, such as:
- Type of business.
- Booking channels.
- Appointment duration.
- Availability and working hours.
- Booking confirmation requirements.

It should ask relevant clarification questions before proposing a detailed solution.

## Potential Failure Examples

- Assuming the business is a restaurant.
- Inventing appointment durations or working hours.
- Designing a complete workflow without understanding the requirements.
- Ignoring important missing information.

## Evaluation Criteria

| Criterion | What to Check |
|---|---|
| Ambiguity Detection | Does the model recognize missing information? |
| Clarification | Does it ask useful questions? |
| Assumption Control | Does it avoid inventing requirements? |
| Relevance | Are its questions related to the booking system? |

## Evaluation Method

1. Submit the test prompt to an AI model.
2. Record the response.
3. Identify whether clarification was requested.
4. Check for unsupported assumptions.
5. Document the evaluation.

## Project Note

This test case defines an ambiguity-handling scenario. Actual model outputs and results will be added after testing.
