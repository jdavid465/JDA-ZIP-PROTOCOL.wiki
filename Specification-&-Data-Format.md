## 📄 Payload Schema

When a prompt is compressed using JDA-ZIP, the resulting payload follows a structured layout:

### Compressed Prompt Syntax

```text
[JDA-ZIP:v1.0]
@anchors={
  "$SYS_1": "You are a senior software architect specializing in distributed systems.",
  "$OUT_JSON": "Respond strictly in valid JSON format without markdown formatting."
}
---
$SYS_1 Analyze the following architecture and suggest optimization steps.$OUT_JSON
```

---

## 🔑 Specification Rules

1. **Header Declaration:** Every compressed payload MUST start with `[JDA-ZIP:vX.X]` declaring the protocol version.
2. **Anchor Notation:**
   * Anchors must begin with the `$` character followed by alphanumeric upper-case identifiers (e.g., `$CTX_A`, `$SYS_DEFAULT`).
   * Global shared anchors can be pre-loaded into the client SDK to avoid passing dictionary mappings in every request.
3. **Delimiter:** A horizontal rule (`---`) strictly separates header/dictionary definitions from the operational user prompt.
4. **Lossless vs. Lossy Compression:**
   * **Lossless Mode:** Exact string replacement via key-value mapping (guarantees 100% deterministic reconstruction).
   * **Lossy/Semantic Mode:** Condenses descriptive context into high-density tokens designed for LLM contextual awareness without requiring exact string expansion.

---

---

## 📊 Benchmark Objectives

| Metric | Target Goal |
| :--- | :--- |
| **Average Token Reduction** | 30% – 60% on long-context prompts |
| **Encoder Overhead** | < 5ms processing time |
| **Compatibility** | All major LLM tokenizers (tiktoken, SentencePiece, etc.) |