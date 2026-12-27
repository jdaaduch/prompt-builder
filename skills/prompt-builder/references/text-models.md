# Chat assistants and API models

Checked against the makers' documentation on 26 December 2026. Recheck anything model-specific.

## Contents

- Shape for a substantial task
- Research and factual work
- Writing
- Analysis and decisions
- Data extraction
- Study help
- Differences between model families
- Reusable system prompts

## Shape for a substantial task

Drop any section that would be empty or obvious.

```text
Goal: [the result, and what it is for]

Context: [facts the model needs; attached material and what each item is]

Requirements:
- [scope, limits, must-haves]

Output: [format, length, audience]

Before you finish, check: [conditions the result must meet]
```

For long source material, put the documents first and the request last, and label each document. Use one kind of delimiter throughout, either headings or XML-style tags.

## Research and factual work

State the question, the date range, the place, and which sources count as good. Ask for a link beside each claim that matters, for disagreements between sources to be shown, and for unknowns to be stated. Only ask for live facts if the tool can search. For work limited to supplied documents, say that the answer must come from them and what to reply when they do not contain it.

## Writing

Give the reader, the purpose, what the reader should do next, the length, and a sample of the user's own writing if voice matters. Say which background facts must stay out of the finished text. A sample is worth more than a list of adjectives.

## Analysis and decisions

List the options, the criteria in order of importance, and any fixed constraint. Ask for a recommendation first, then the evidence, the assumptions, and what would change the answer. For arithmetic, ask for it to be worked out or run with a tool before the figure is given.

## Data extraction

Give the exact fields, types, and allowed values. Say what to return for a missing or unclear value. Include one ordinary example and one awkward one. Use the API's structured output feature when it exists instead of pleading for valid JSON.

## Study help

Say the course level, what the user already understands, and whether they want an explanation, practice, or feedback on their own attempt. For learning, ask for one question at a time and a hint before the solution.

## Differences between model families

**OpenAI GPT.** Start from the simplest prompt that states the result, and remove broad rules about formatting or style unless the user relies on them. For unsupervised work, say how to verify the result and leave the approach open. When turning notes into a message, name the audience and purpose so internal detail stays out.
Source: https://developers.openai.com/api/docs/guides/prompt-guidance

**Claude.** Be explicit about scope and the finished result. XML-style tags help separate mixed material. Recent models write concisely, so ask for full detail when omissions would be costly. Ask directly for extra polish on visual work. A request to write out its reasoning in the reply can be refused.
Source: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices

**Gemini.** Be direct. Put key rules and format first, but with long context supply the material first and the question at the end. Answers are brief by default, so ask for depth if wanted. Gemini 4 and recent Flash models ignore `temperature`, `top_p`, and `top_k`.
Source: https://ai.google.dev/gemini-api/docs/prompting-strategies

**Small or local models.** Use short, flat instructions, one task at a time, with an example of the output. Ask which model is running if the format is strict.

**Any other model.** Use the general shape above and check its official guide.

## Reusable system prompts

Write standing behavior, not a single task: who it serves, what it helps with, what it should do when information is missing, when to hand over to a person, and the default format. Avoid piling up rules for one-off failures. Suggest three to five test inputs, including one it should decline and one with missing information. A rule that must always hold also needs enforcing in the application, since a prompt is not a guarantee.
