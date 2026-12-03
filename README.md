# RPGkb — AI Knowledge Base & Dependency Explorer for RPGLE, CLLE & Db2

**RPGkb** turns your legacy and modern RPG codebases into a searchable, conversational knowledge base directly inside Visual Studio Code—complete with clickable source-line citations, `DSPPGMREF` dependency awareness, and **Bring Your Own Key (BYOK)** privacy.

Whether you are onboarding onto an undocumented ERP monolith, tracing impact before modifying a Db2 physical file, or modernizing fixed-format RPG, **RPGkb** answers architectural and business-rule questions grounded strictly in your actual source code.

---

## Key Features

* **Zero-Setup Single-File & Multi-Tab Indexing:** Open any `.rpgle`, `.sqlrpgle`, `.rpg`, `.clle`, or `.dds` file—via **Code for IBM i**, **MDCMS**, or local folders—and click the **✨ Index Active File** or **📚 Index Open Tabs** button in your editor toolbar.
* **Full Library Extraction & `DSPPGMREF` Call Graph:** Extract entire source physical files (`QRPGLESRC`, `QCLSRC`, `QDDSSRC`) and compiled object cross-references (`DSPPGMREF`) over SSH via **Code for IBM i** with a single command.
* **RPG-Aware Structural Chunking:** Automatically strips SEU sequence numbers (columns 1–5) to save ~25% context tokens and splits source code along `BEGSR` / `ENDSR` and `DCL-PROC` / `END-PROC` boundaries.
* **100% Local Hybrid Vector + Keyword Search:** Uses embedded **LanceDB** and local ONNX code embeddings (`768-dim`) inside `.rpgkb/`—combining semantic understanding with exact keyword matching for indicators (`*IN45`), opcodes, and 6-character Db2 field names.
* **Clickable Source-Line Citations:** Every answer includes interactive `[PROGRAM:LINE]` badges that jump straight to the exact subroutine or line number in your editor.
* **Enterprise Privacy & BYOK (Bring Your Own Key):** Your vector database never leaves your machine. Connect directly to your own **Google Gemini**, **OpenAI**, or **100% air-gapped local Ollama** model (such as `granite3.2:8b` or `qwen2.5-coder`).

---

## Quick Start

### 1. Configure Your AI Provider (BYOK)
1. Open VS Code Settings (`Ctrl+,` on Windows/Linux or `Cmd+,` on Mac).
2. Search for **`RPGkb`**.
3. Choose your provider and enter your credentials:
   * **Google Gemini (Default):** Set `Rpgkb: Provider` to `gemini`, paste your API key into `Rpgkb: Api Key`, and set `Rpgkb: Model` to `gemini-3.5-flash-lite` (or `gemini-4-hydrogen`).
   * **OpenAI:** Set `Rpgkb: Provider` to `openai`, paste your API key, and set `Rpgkb: Model` to `gpt-4o-mini`.
   * **Local / Air-Gapped Ollama:** Set `Rpgkb: Provider` to `ollama`, leave `Api Key` blank, and set `Rpgkb: Model` to `granite3.2:8b` (requires Ollama running locally on port `11434`).

### 2. Index Your RPG / CL Code
Choose whichever workflow fits your task:
* **Single Open File (Fastest Trial):** Open any RPGLE/CLLE/DDS source file and click the **✨ (`RPG KB: Index Active File & Open Chat`)** icon in the top-right editor bar.
* **Multiple Open Tabs (Code for IBM i / MDCMS):** Open several related programs, then click **📚 (`RPG KB: Index Open Tabs / Specific Members`)** in the editor toolbar or bottom status bar to index all open tabs, cherry-pick specific tabs, or type member names manually.
* **Full IBM i Library:** Connect via **Code for IBM i**, open the Command Palette (`Ctrl+Shift+P` / `Cmd+Shift+P`), and run **`RPG KB: Index IBM i Library`**.

### 3. Ask Questions & Trace Code
Open the chat panel anytime via **`Ctrl+Alt+R`** (`Cmd+Alt+R` on Mac) or **`RPG KB: Open Chat`**:
* *"Which programs update ORDHDR and what credit validations run before the write?"*
* *"Explain subroutine VALORD step by step."*
* *"Where is indicator \*IN45 set or checked?"*
* Use **Up (`↑`) / Down (`↓`) Arrow keys** in the chat box to recall and edit previous questions, and click any **`PROGRAM:LINE`** badge to inspect the source line.

---

## Data Privacy & Storage

* **Local Index:** All extracted source files and LanceDB vectors are stored locally inside `<workspace>/.rpgkb/`. Add `.rpgkb/` to your `.gitignore` so local indexes are not committed to Git.
* **No Intermediary Servers:** RPGkb communicates directly from your VS Code instance to your configured LLM endpoint (`Gemini`, `OpenAI`, or `localhost` Ollama).

---

## Requirements & Compatibility

* **VS Code** `1.95.0` or newer.
* Works standalone on local RPG/CL/DDS files and integrates seamlessly with **Code for IBM i** and **MDCMS** workflows.

---

## Feedback & Preview Notice

RPGkb is currently in **Public Preview**. Please report issues or feature requests on our GitHub repository.

