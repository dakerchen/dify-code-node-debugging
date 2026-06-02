# Dify Code Node Debugging

A practical skill for debugging Dify workflow Code Nodes when outputs, schemas, or payloads do not match.

## 中文

### 一句话

排查 Dify 工作流里的 Code Node 报错，快速判断是输出契约、payload 还是代码逻辑问题，并给出可以直接替换的修复方案。

### 适合解决的问题

1. 节点返回 `null`
2. 只出第一条结果
3. `is not an array`
4. JSON 解析失败
5. 顶层数组被 schema 拒绝
6. structured output 和真实 payload 不一致
7. 下游字段对不上
8. `matched_url` 之类的匹配结果一直为空

### 它做什么

1. 先判断是输出契约、解析、提示词、上游数据还是字段对齐问题
2. 给出可直接替换的修复方案，而不是泛泛建议
3. 判断问题应该修 Code Node，还是应该回到上游流程修

### 不适合什么

1. 一般 Python 调试
2. 没有运行时 payload、schema、prompt 或报错信息的纯猜测
3. 与 Dify 无关的架构讨论

### 安装

把这个目录放到你的 Codex skills 目录中即可，例如：

```bash
~/.codex/skills/dify-code-node-debugging
```

如果你使用打包后的技能归档，解压后确保 `SKILL.md` 位于根目录。

### 目录说明

- `SKILL.md`：技能正文
- `references/playbook.md`：常见症状与修复模式
- `references/iteration-notes.md`：抽象后的迭代依据
- `agents/openai.yaml`：界面元数据

### 快速示例

**输入**

> Dify Code Node 报 `is not an array`，我现在返回的是 `json.dumps(list)`。

**输出**

> 先判断这是输出契约不一致，不是字符串内容问题。应返回真实的 Python list，而不是 JSON 字符串。

---

## English

### One line

Turn Dify Code Node failures into a clear root cause and a paste-ready fix.

### When to use

Use this skill when you see any of the following:

1. The node returns `null`
2. Only the first item shows up
3. `is not an array`
4. JSON parsing fails
5. A top-level array is rejected by schema validation
6. Structured output does not match the real payload
7. Downstream field names do not line up
8. A match result such as `matched_url` keeps coming back empty

### What it does

1. Check the output contract before touching logic
2. Separate contract mismatch, parsing issues, prompt drift, upstream data absence, and key normalization problems
3. Return paste-ready Python code, prompt text, or schema fixes
4. Decide whether the real fix belongs in the Code Node or upstream

### Not for

1. General Python debugging
2. Broad workflow architecture discussion
3. Guessing without a real runtime payload, schema, prompt, or error message

### Installation

Place the folder in your Codex skills directory, for example:

```bash
~/.codex/skills/dify-code-node-debugging
```

If you use a packaged archive, make sure `SKILL.md` sits at the archive root after extraction.

### Folder layout

- `SKILL.md`: skill instructions
- `references/playbook.md`: symptom-to-fix patterns
- `references/iteration-notes.md`: what was generalized from prior usage
- `agents/openai.yaml`: UI metadata

### Quick example

**Input**

> Dify Code Node says `is not an array`, but I’m returning `json.dumps(list)`.

**Output**

> This is an output contract mismatch, not a string-content problem. Return a real Python list instead of a JSON string.

### License

MIT
