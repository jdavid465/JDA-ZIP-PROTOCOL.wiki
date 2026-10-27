# JDA-ZIP Protocol Architectural Specification

Welcome to the official technical specification for the **JDA-ZIP Protocol** (GPLv3).

The **JDA-ZIP Protocol** is an open, client-side semantic compression architecture engineered to optimize token utilization in Large Language Model (LLM) prompts. By replacing redundant textual constructs, verbose system instructions, and recurring context with local semantic anchors and dynamic dictionary mappings, JDA-ZIP achieves significant token reduction prior to API payload transmission.

---

## 🎯 Core Objectives

1. **Token Optimization:** Substantially reduce input token count per API request without losing logical or semantic intent.
2. **Cost Reduction:** Lower operational costs for developers and enterprise applications relying on pay-per-token LLM endpoints (e.g., OpenAI, Anthropic, Google Gemini).
3. **Latency Mitigation:** Decrease processing overhead and Time-To-First-Token (TTFT) by reducing prompt payload size.
4. **Standardization:** Establish a universal, cross-language semantic compression framework for AI applications.

---

## 🏗️ System Architecture & Workflow

The protocol operates in a two-stage lifecycle: **Client-Side Compression (Encoding)** and **Local Semantic Reconstruction (Decoding)**.

---

### Key Components

* **Semantic Anchors ($SA):** Compact identifiers representing frequently used instructions, prompt structures, or multi-turn context blocks.
* **Local Dictionary Registry:** A client-side cache storing key-value pairs where keys are short tokens and values are full context strings.
* **Compression Pipeline:**
  1. **Pattern Detection:** Scans raw prompts for matching dictionary entries or repetitive sub-trees.
  2. **Anchor Substitution:** Replaces redundant blocks with lightweight anchor tags.
  3. **Header Injection:** Appends a minimal protocol header to instruct the receiver model or middleware on how to interpret the compressed payload.

--

## ⚙️ Core Components Breakdown

### 1. Header Resolver
* **Purpose:** Validates the protocol version tag (e.g., `[JDA-ZIP:v1.0]`) at the very beginning of the payload.
* **Behavior:** If the version is unsupported or missing, the parser falls back to raw prompt handling, ensuring backward compatibility and preventing API errors.

### 2. Anchor Store (`@anchors`)
* **Purpose:** Manages the dictionary mapping of keys to high-density semantic definitions.
* **Behavior:** Intercepts macro definitions (such as `$SYS_1` or `$OUT_JSON`) and substitutes them dynamically into the prompt stream during the reconstruction phase before sending it to the LLM.

### 3. Delimiter Parser (`---`)
* **Purpose:** Acts as a strict boundary marker.
* **Behavior:** Separates static dictionary metadata (headers and anchors) from the dynamic user input execution string, avoiding context bleed between instructions and prompt data.

### 4. Compression Engine (Lossless & Lossy)
* **Lossless Module:** Performs exact string-to-key replacements, guaranteeing 100% data integrity upon expansion.
* **Lossy Module:** Condenses verbose instructions into compact semantic tokens optimized for LLM tokenizers (like Tiktoken), maximizing token reduction on long-context prompts.

---

---

## 📈 Optimization Pipeline & Data Flow

1. **Ingestion Stage:** The client SDK captures the raw text prompt and checks the global dictionary cache.
2. **AST Parsing:** Variables and anchors (like `$SYS_1`) are resolved and substituted against the active schema version.
3. **Transmission:** The high-density compressed payload is dispatched to the LLM endpoint, drastically reducing input token overhead.
4. **Reconstruction:** On the model's receiving boundary, the server-side extension or local interpreter expands the semantic tags back into full-context instructions if lossless mode is active.