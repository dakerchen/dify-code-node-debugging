---
name: dify-code-node-debugging
description: Use when debugging Dify or Dify-compatible workflow Code nodes that return null, only one item, invalid array/object output, schema validation errors, JSON parsing failures, structured-output drift, wrong downstream fields, or errors such as "is not an array". Also use when the user provides a Code node input, output variable declaration, schema, prompt, current Python code, runtime payload, or exact workflow error and wants a directly usable fix.
---

# Dify Code Node Debugging

## Overview

Turn a vague Dify Code node failure into a clear root-cause class and a directly usable repair. The priority is output contract first, live payload second, code logic third.

## Use Boundary

Use this skill when the task is about a Dify or Dify-like workflow Code node, usually Python, and the user has at least one concrete artifact:

1. Output variable declaration or downstream field name.
2. Structured output schema.
3. Current `main(*args, **kwargs)` code.
4. Runtime input payload, raw `text`, `body`, or upstream output.
5. Exact error message or observed output.
6. Related LLM prompt when the Code node parses model output.

Do not use it for general Python debugging, broad workflow architecture, or prompt writing without a runtime contract.

## Evidence Gate

Before proposing a fix, classify available evidence:

| Evidence | Why it matters |
| --- | --- |
| Declared output type | Determines whether Dify expects string, object, array, or array item type |
| Returned Python value | Must match the declared output, not just look correct as JSON text |
| Schema top-level type | Dify validators may reject a top-level array even when Python can return one |
| Live payload | Displayed structured output may hide raw data or only expose the first item |
| Downstream selector | A correct upstream return can still fail if field names drift |
| Prompt contract | LLM reasoning text, Markdown fences, or missing fields can break parsing |
| Upstream fetch scope | A `null` match may mean the target record was never fetched |

If a critical item is missing, say what is missing and give the safest next inspection step. Do not invent field names or assume the schema.

## Root-Cause Classes

| Class | Typical signal | Repair layer |
| --- | --- | --- |
| Contract mismatch | `is not an array`, object/list disagreement, schema rejects top-level array | Output declaration, schema, or return shape |
| Parsing mismatch | JSON string, escaped JSON, nested `text`, only first item parsed | Code node parsing |
| Prompt/schema drift | Prompt asks for fields not in schema, model emits reasoning text | Prompt and schema alignment |
| Upstream absence | `matched_url` or target item remains `null` | Upstream pagination, filtering, merge, or fetch scope |
| Key normalization mismatch | Same-looking names/dates/URLs fail to match | Code node normalization |
| Missing business branch | All baseline fields are `null`, but logic treats it as abnormal | Business rule branch, not generic exception handling |

## Debugging Flow

1. Start with the symptom and exact error.
   - Do not rewrite the Code node first.
   - Decide whether the failure is contract, parsing, prompt/schema, upstream, key normalization, or missing branch.

2. Check the output contract before code logic.
   - If Dify expects an array, return a real Python list, not a JSON string.
   - If Dify's schema layer rejects a top-level array, wrap the array in an object such as `{"items": [...]}` and align downstream selectors.
   - Keep output keys stable across normal, empty, and exception paths.

3. Inspect the live payload before trusting UI summaries.
   - If only one item appears, inspect raw `text` or the full upstream payload.
   - If a match is `null`, list the actual candidate keys in the payload before changing matching rules.
   - If the target record is not present, stop node-only edits and check upstream fetch scope.

4. Decide the correct repair layer.
   - Code fix: parsing, normalization, output shape, matching.
   - Prompt fix: JSON-only output, allowed fields, long text as JSON string.
   - Schema fix: top-level object/array alignment, missing field, nullable handling.
   - Upstream fix: pagination, query scope, merge, page index, or source field.

5. Absorb user corrections without copying correction wording.
   - If the user says "not this", "still null", or "this should be Array string", treat it as a signal to reclassify the root cause.
   - Do not put process phrases such as "not X" into the final fix unless they are needed to explain the boundary.
   - Return the corrected contract and replacement artifact, not a transcript of the disagreement.

6. Return a directly usable answer.
   - State the root cause in one sentence.
   - Provide pasteable code or replaceable prompt/schema text.
   - Include one verification check for upstream input and one for downstream output.

## Reference Files

Read only when needed:

1. `references/playbook.md`: symptom-to-fix patterns and pasteable code snippets.
2. `references/iteration-notes.md`: what was generalized from prior local usage and what was not treated as confirmed evidence.

## Final Answer Shape

Use this structure unless the user asks for code only:

```text
判断：这是 [root-cause class]。

依据：
1、[observed contract / payload / error]
2、[why this points to the class]

可直接替换：
[code or prompt/schema block]

验证：
1、[expected output shape]
2、[upstream or downstream check]
```

If evidence is insufficient, replace "可直接替换" with "下一步先查" and list the smallest concrete inspection needed.
