# Dify Code Node Debugging Playbook

## Symptom Map

| Symptom | Likely cause | First check | Repair pattern |
| --- | --- | --- | --- |
| `is not an array` | Returned JSON text or object while output expects array | Declared output type and actual Python return value | Return a real list, or change schema/selector |
| Top-level array rejected | Validator expects object top level | Schema top-level type | Wrap array in `{"items": [...]}` |
| Only first item appears | UI structured output is narrower than raw text | Raw `text` field | Parse raw JSON yourself |
| `null` after code looks correct | Target record absent or key mismatch | Actual candidate keys in payload | Check upstream first, then normalize keys |
| JSON parsing error | Stringified, escaped, fenced, or mixed prose output | Raw model output | Strip fences, decode once/twice, tighten prompt |
| Prompt field missing from schema | Prompt/schema drift | Prompt required fields vs schema fields | Align both before code edits |
| All baseline values are `null` | Missing business branch | Whether no baseline is valid | Add explicit no-baseline branch |

## Contract Repairs

### Dify expects array

Do not return a JSON string.

```python
def main(*args, **kwargs):
    items = build_items(kwargs)
    return items
```

Use this only when the platform output declaration truly expects the whole node result to be an array.

### Platform expects object with array field

Use this when the schema or downstream selector expects an object top level.

```python
def main(*args, **kwargs):
    items = build_items(kwargs)
    return {"items": items}
```

Then make downstream nodes read `items`.

### Stable return keys

For Dify nodes with named outputs, keep the same keys on every path.

```python
def main(*args, **kwargs):
    try:
        items = build_items(kwargs)
        return {"items": items}
    except Exception:
        return {"items": []}
```

Do not return debug-only keys unless the user explicitly asks for a diagnostic version.

## Defensive Parsing

Use this after identifying the real source field. Do not parse every field blindly.

```python
import json
import re

def strip_code_fence(text):
    if not isinstance(text, str):
        return text
    value = text.strip()
    match = re.match(r"^```(?:json)?\s*(.*?)\s*```$", value, re.S)
    return match.group(1).strip() if match else value

def parse_maybe_json(value):
    current = value
    for _ in range(2):
        if isinstance(current, (dict, list)):
            return current
        if isinstance(current, str):
            text = strip_code_fence(current)
            try:
                current = json.loads(text)
                continue
            except Exception:
                repaired = text.replace("\\n", "\n").replace('\\"', '"')
                if repaired != text:
                    try:
                        current = json.loads(repaired)
                        continue
                    except Exception:
                        pass
        break
    return current
```

## Matching Repairs

### Confirm presence before matching

If a result such as `matched_url` remains `null`, first output or inspect the candidate values in the live payload. If the target value is absent, the Code node is not the right repair layer.

Common upstream causes:

1. Page index only fetched one page.
2. Search scope filtered out the target record.
3. Merge node kept only the first branch or first item.
4. The data is inside raw `text`, not structured output.

### Normalize user-facing keys

Use normalization for names, dates, and URLs when the values are semantically same but formatted differently.

```python
def normalize_text(value):
    if value is None:
        return ""
    return "".join(str(value).split()).lower()
```

Do not normalize away meaningful punctuation in IDs, codes, or URLs unless the user confirms it is safe.

## Prompt And Schema Repairs

### JSON-only prompt contract

Use when model output includes explanation, Markdown, or reasoning text.

```text
Only output valid JSON. Do not output Markdown, comments, reasoning, or extra text.
Use exactly these top-level fields: ...
If no value exists, use null or [] according to the schema.
If a long report is required, put it inside a JSON string field.
```

### Prompt/schema alignment

Before changing code, compare:

1. Fields requested in prompt.
2. Fields allowed by schema.
3. Fields consumed downstream.

If any field exists in only one layer, align the contract first.

## Business Branch Repairs

### No historical baseline

When all prior-period values are `null`, do not treat it as a normal continuity failure.

```python
if prior_values and all(value is None for value in prior_values):
    return {
        "status": "no_historical_baseline",
        "reason": "No prior-period baseline exists, so continuity cannot be assessed normally."
    }
```

Adapt field names to the user's declared output contract.

## Response Patterns

### Direct fix

```text
判断：这是输出契约不一致。

依据：
1、节点声明的是 Array string，但当前返回的是 JSON 字符串。
2、Dify 校验的是 Python 返回值类型，不是字符串内容看起来像数组。

可直接替换：
[code]

验证：
1、节点返回值应是 list。
2、下游继续按原数组变量读取。
```

### Evidence missing

```text
现在还不能直接改代码。

缺口：
1、缺少节点输出变量声明。
2、缺少当前真实输入 payload。

下一步先查：
把运行日志里的输入、输出声明和报错原文贴出来；我再判断是契约问题还是解析问题。
```
