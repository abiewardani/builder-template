# Vibe Coding Template (AI-First)

This repository is structured to facilitate **Vibe Coding** with Cursor, ensuring AI agents like Cursor Composer or Chat have clear context and guardrails.

## 📂 Folder Structure

- **`docs/`**: The **Source of Truth**. AI should read this first.
    - `00-vision.md` to `10-open-questions.md`: Detailed specs.
    - `guardrails.md`: Rules for AI behavior.
- **`planning/`**: High-level roadmaps and milestones.
- **`prompts/`**: Reusable prompts for specific roles (Architect, Backend, etc.).
- **`src/`**: Source code directory.
- **`tests/`**: Testing suites.
- **`.cursor/`**: Configuration for Cursor.
    - `rules.md`: Critical instructions for Cursor to prevent hallucinations.

## 🚀 How to Use

1.  **Define Requirements**: Fill out the markdown files in `docs/` completely.
2.  **Commit**: Save your changes to git.
3.  **Start Coding**: Open Cursor and point it to the docs.
    *   *Prompt:* "Implement the feature described in `docs/02-scope.md` following the architecture in `docs/05-architecture.md`."
4.  **Guardrails**: If Cursor hallucinates, refer it to `.cursor/rules.md`.

## 🧠 AI Principles

*   **No Hallucinations**: AI must not invent business rules not present in `docs/`.
*   **Traceability**: Every line of code should be traceable to a requirement.
*   **Context**: Keep docs updated; they are the brain of the project.
