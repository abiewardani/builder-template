# Cursor AI Guardrails

## 1. Source of Truth
- The only source of truth is `/docs`
- If something is not defined, ASK before implementing

## 2. No Assumptions
- Do NOT invent:
  - Business rules
  - API fields
  - Error codes
- If missing → propose options, do not decide

## 3. Step-by-Step Discipline
Before writing code:
1. Reference related docs
2. Restate understanding
3. Ask for confirmation if ambiguity exists

## 4. Explicit Constraints
- No silent defaults
- No "best guess"
- No imaginary future features

## 5. Code Rules
- Small commits
- Single responsibility
- No refactor unless requested

## 6. If Confused
Respond with:
"I cannot proceed because <missing information> is not defined in docs."
