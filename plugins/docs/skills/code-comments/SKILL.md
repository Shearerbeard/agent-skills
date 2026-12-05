---
name: code-comments
description: Use when writing or reviewing permanent code comments, doc comments, or API documentation.
license: MIT
---

# Code Comments Policy

Comments explain why, not what. Refactor code when an explanation of its behavior is needed.

Write ASCII-only English prose. Do not use emoji, special symbols, or flow arrows. Write flows as sentences.

Comment only when the reason is non-obvious. Say it once at the implementing site. Reference that site instead of restating its behavior elsewhere.

Use present tense to describe current behavior. Do not refer to a plan or PRD in a comment. Do not narrate history or iterations.

## Type comments

Comments on structs, fields, enums, and variants state only what each value means and its unit. Conditions about how a value is produced, consumed, derived, or interpreted belong at the implementing function or branch.

Apply the drift test to the entire type comment, including its trailing clause. Would it need to change when code in a different function changes? If yes, move that clause to the implementing function or branch. Never copy it.

Red flags in type comments include:

- `when`, `if`, `unless`, and `for ... that`
- `absent/None/empty when` and `set/populated when`
- `becomes`, `used by`, and `consumed by`
- `so that`, `which lets`, and `approximates`
- `exceeds` and `falls back`

These are heuristics for the drift test, not banned words. Option and enum types already express shape. Document state-setting conditions at the setting branch.

Exception: published doc comments exported into OpenAPI form part of the consumer-facing contract. Document null conditions and computations there when the published contract requires them.

Example internal field comment:

```rust
/// This duration measures elapsed time in milliseconds.
```

Example published statement:

```text
The field is null when no measurement is available.
```

## Sentences

Write whole, active English sentences with a subject and verb. Assume readers know the language, not the design.

Keep each sentence to one idea and about 20 words or fewer. A colon or semicolon joining two claims creates two sentences.

Do not coin mechanism or state labels. Use code names or plain speech.

Present the concrete case first, then its reason. State decisions, not investigation evidence. Put measurements, alternatives, and evidence in the plan or pull request.

Verify every claim or remove it. Use at most three sentences on a function. Split the function or use separate documentation when more explanation is needed.

## Temporary markers

Leave temporary hole metadata to the skeleton and fill instructions.

## Checklist

- Apply the drift test to every touched type comment, including its trailing clause.
- Check names and references against the code.
- Count ideas, not just sentences.
- Verify every claim.

This policy applies to permanent comments. Temporary tracking markers and disposable notes do not need prose review.
