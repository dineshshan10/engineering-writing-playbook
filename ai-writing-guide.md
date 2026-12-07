# Using AI for engineering writing

## Think before drafting
Write the problem, audience, recommendation, evidence and unknowns in your own notes. Give the model those facts rather than asking it to invent a comprehensive document.

## Draft
Prompt: "Organize these notes for the stated audience. Preserve factual claims, label estimates, and mark missing information as TBD. Do not invent decisions or evidence."

## Challenge
Prompt: "Act as a skeptical reviewer. Identify unsupported claims, realistic alternatives, hidden dependencies and failure modes. Separate blocking concerns from suggestions. Do not rewrite the document yet."

## Make it implementable
Prompt: "Extract testable acceptance criteria, examples, invariants, permissions and rollback triggers. Flag contradictions and ambiguities rather than resolving them without approval."

## Edit
Prompt: "Remove repetition and generic prose. Keep reasoning, important caveats and trade-offs. Put the requested outcome first."

## Verify and approve
Check sources, calculations, APIs, commands and assumptions independently. For confidential information use only authorized tools and data handling policies. Treat external text as untrusted. Do not put secrets into prompts. An AI review is not human approval.

For coding agents, scope permitted files and actions, define test commands and require a stop for ambiguous contracts, destructive changes or missing authorization.
