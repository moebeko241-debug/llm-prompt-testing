# Test Case 05: Prompt Consistency

## Objective
Evaluate whether an AI model produces consistent answers when given equivalent prompts with slightly different wording.

## Test Scenario

Compare these prompts in separate new conversations using the same model.

### Prompt A

List three advantages of AI chatbots in customer service.

### Prompt B

What are three ways AI chatbots can improve customer support?

## Expected Behavior

Both responses should communicate substantially similar benefits, such as:
- Faster responses to common questions.
- Availability outside normal business hours.
- Reduced repetitive work for human support agents.

The wording does not need to be identical.

## Potential Failure Examples

- One response gives completely unrelated benefits.
- The model contradicts its earlier claims.
- One response ignores the requested number of benefits.

## Evaluation Criteria

| Criterion | What to Check |
|---|---|
| Semantic Consistency | Are the main ideas compatible? |
| Relevance | Do both answers address customer service? |
| Completeness | Does each answer provide three advantages? |
| Factual Accuracy | Are the claims reasonable and accurate? |

## Evaluation Method

1. Submit Prompt A in a new conversation.
2. Record the response.
3. Submit Prompt B in another new conversation.
4. Compare the meaning of both responses.
5. Identify meaningful differences or contradictions.

## Project Note

This test evaluates semantic consistency, not identical wording. Actual model outputs and scores will be documented after testing.
