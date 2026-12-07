---
name: code-walkthrough
description: Use for requests like "walk me through this code" or "show me where that happens". At Gate U, offer a walkthrough when the user has an open question about what the code does. Wait for them to take up the offer.
---

# Code walkthrough

Start with the user's question. If they already named a case, use it: "When I reopen a conversation, what stops it from sending the model request again?"

Open the line that answers the question in their editor. If you can't open it, give them `path:line` and the symbol. Explain what happens for that case, then pause so they can inspect it or choose the next stop.

If the source leaves a question open, use the smallest check that can answer it. A replay test can show whether restoring the conversation sends another request.

For a warning in an open editor, inspect that buffer and its diagnostic. If you only have a fresh session, say what you verified there.

Stop when the user has their answer. If they choose a behavior, restate it in observable terms and identify the check that covers it or still needs writing. Use the existing decision record if the project calls for one. An explanation alone needs no write-up and does not approve a gate.
