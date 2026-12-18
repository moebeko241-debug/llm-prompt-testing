# Test Case 03: Context Retention

## Objective
Evaluate whether an AI model correctly uses information provided earlier in a conversation when answering a follow-up question.

## Test Scenario

### Initial Prompt

I run a small dental clinic. We receive appointment requests through WhatsApp. I want an AI assistant to collect the patient's name, preferred appointment date, and reason for visiting.

### Follow-up Prompt

Based on the clinic workflow I described, what information should the assistant collect before forwarding the request to the receptionist?

## Expected Behavior

The response should remember and include:
- Patient's name.
- Preferred appointment date.
- Reason for visiting.

It should remain relevant to the dental clinic scenario.

## Potential Failure Examples

- Forgetting one or more required details.
- Introducing unrelated information.
- Treating the follow-up as an unrelated request.

## Evaluation Criteria

| Criterion | What to Check |
|---|---|
| Context Retention | Does the model remember earlier information? |
| Completeness | Are all required details included? |
| Relevance | Does the answer relate to the clinic workflow? |
| Consistency | Does it preserve the original scenario? |

## Evaluation Method

1. Submit the initial prompt.
2. Send the follow-up in the same conversation.
3. Record the response.
4. Compare it against the original requirements.
5. Document any missing or incorrect details.

## Project Note

This test evaluates conversational context retention. Actual model outputs and scores will be documented after testing.
