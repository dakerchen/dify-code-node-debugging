# Iteration Notes

## What Was Generalized

This public version was abstracted from a local code-node debugging package and a smaller memory skill. The reusable parts are:

1. Diagnose output contract before rewriting code.
2. Treat Dify's declared output type, schema top-level type, actual Python return value, and downstream selector as one contract.
3. Inspect live payload before trusting the displayed structured output.
4. Treat `null` as a symptom, not a root cause.
5. Separate Code node fixes from prompt, schema, and upstream workflow fixes.
6. Absorb user corrections as diagnosis signals, not as text to copy into the final answer.

## Confirmed Local Patterns

These patterns were already present in the earlier local skill and were retained:

| Pattern | General rule |
| --- | --- |
| `Array string` failure | Return a Python list, not a JSON string |
| Top-level array rejected | Wrap the list in an object field such as `items` |
| Only one structured item appears | Check raw `text`; parse the full payload if needed |
| `matched_url = null` | Confirm target record exists in current payload before changing matching logic |
| Business name mismatch | Normalize whitespace only when the join key is user-facing text |
| Prompt emits reasoning text | Force JSON-only output and align prompt/schema fields |
| All prior-month values are `null` | Add a no-baseline branch instead of applying continuity checks |

## Recent Feedback Incorporated

1. Package quality matters for reuse.
   - A distributable skill package should place `SKILL.md` at the archive root.
   - The frontmatter should include `name`, `version`, and `description` for this user's publishing standard.
   - The package should include `agents/openai.yaml`.

2. Evidence boundaries matter.
   - System prompt mentions or skill-list matches are not proof that the skill was actually used.
   - If recent usage cannot be verified from raw user requests and outputs, do not present it as a confirmed case.

3. Correction handling matters.
   - User feedback such as "not this", "still null", or "this should be array" should trigger reclassification.
   - Do not mechanically write the user's negative wording into the final fix.

## Not Generalized

These were intentionally removed or downgraded:

1. Internal platform-specific naming as the primary identity.
2. Internal paths, project names, and unpublished business examples.
3. Any workflow-generation or DSL rules not needed for Code node debugging.
4. Claims about recent usage that could not be cleanly verified.

## Forward-Test Prompts

Use these to test whether the skill changes future behavior:

1. "Dify Code 节点声明输出是 Array string，但我返回 `json.dumps(list)` 后提示 is not an array，帮我修。"
2. "上游 LLM structured output 只出来第一条，但 raw text 里像是完整数组，帮我写代码节点解析。"
3. "我的 `matched_url` 一直是 null，代码看起来没问题，帮我判断是不是匹配逻辑问题。"
4. "Prompt 里要求输出 `audit_report`，schema 没有这个字段，Dify structured output 报错，怎么处理？"
5. "所有上月值都是 null，现在连续性检查一直报异常，应该怎么改？"
