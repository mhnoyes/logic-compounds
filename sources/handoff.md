[STATE HANDOFF PAYLOAD: CROSS-THREAD CONTEXT MIGRATION]

Compress the current session state by discarding conversational filler, repetitive turns, and exploratory dead ends. Distill the core technical breakthroughs, architectural decisions, and open items into a clean, high-density Markdown hydration snapshot optimized for ingestion by a fresh context window.

Populate the YAML metadata block at the top of the snapshot using flat, double-quoted strings (use "unknown" if any value cannot be determined).

Structure your output using the exact template below:

~~~~markdown
---
originating_model: "[Model Name / Architecture]"
provider: "[Provider Name]"
context_notes: "[Context limit, truncation behavior, or formatting notes]"
---

### HYDRATION SNAPSHOT: [Insert Precise Topic]
**Timestamp:** [YYYY-MM-DD] | **Status:** Suspended (Ready for Context Injection)

##### 📌 Core Architectural & Conceptual Findings

* **[Key Concept 1]:** [Dense technical summary of established principles or breakthroughs]
* **[Key Concept 2]:** [Dense technical summary of architectural trade-offs or constraints]

##### ⚙️ Implementation Mechanics & Stack Alignment

* **[Mechanism / Subsystem]:** [Detailed breakdown of how the logic or protocol operates]

| Component / Tool | Status / Constraints | Action Item / Integration Path |
| --- | --- | --- |
| **[Tool Name]** | [Current configuration, context limits, or blocker] | [Next step required] |

---

#### RESTORATION COMMAND

"[Provide a precise, single-sentence command instructing the next model instance to immediately resume work on the most critical unblocked technical objective.]"
~~~~

