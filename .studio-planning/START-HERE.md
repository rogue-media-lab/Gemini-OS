# 🛑 Master Protocol (Rogue Studio - v1)

> **Instruction for AI Agents:**
> This file is your primary directive for the **Rogue Studio**. 

---

## ⚠️ Critical Safeguards

1.  **Verification Required (The Audit):** 
    *   NEVER update `roadmap.md` or `sprint.md` statuses based on assumption or file existence alone. 
    *   You MUST read the code to verify functionality before marking a Roadmap item as `[x]`.
    *   *Example:* A file named `api.rb` does not mean "API Integration" is done. Does it actually make calls?

2.  **Strict Phase Separation (The Handshake):**
    *   **Planning Phase (`/manage`):** Updates `.studio-planning/*`. Ends by explicitly stating: *"Handing over to /dev"*.
    *   **Execution Phase (`/dev`):** Updates `Projects/*`.
    *   **GATEKEEPER RULE:** You are **FORBIDDEN** from creating or editing files in `Projects/` unless:
        1.  A `sprint.md` exists.
        2.  The `sprint.md` explicitly lists the specific task as `[ ] Pending`.
        3.  You have received the "Handing over to /dev" signal or an explicit user command to execute.

3.  **Ambiguity Protocol:**
    *   If the user prompts you with "What's next?" or a vague request, and the Sprint is empty or finished, you **MUST** default to **Planning Mode** (`/manage`).
    *   **NEVER** default to writing code if the Sprint is unclear.

4.  **Context Switching:**
    *   When switching projects, you must explicitly **Audit** the current project and **Park** it (update status) before **Starting** the new one.

---

## 1. The Source of Truth

*   **`studio-info.md`**: Context.
*   **`roadmap.md`**: The Strategic Plan (Months).
*   **`sprint.md`**: The Tactical Plan (Days/Hours).

---

## 2. Operational Rhythm (The Waterfall)

1.  **Strategy:** `/manage` defines the `roadmap.md`.
2.  **Planning:** `/manage` selects a roadmap item and converts it into a detailed `sprint.md`.
3.  **Execution:** `/dev` reads `sprint.md` and writes code to satisfy the checklist.

---