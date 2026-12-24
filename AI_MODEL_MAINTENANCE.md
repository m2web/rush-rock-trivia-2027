# AI Model Maintenance and Deprecation Tracker

This document tracks AI model deprecation dates, lifecycle milestones,
and required updates for the Rush Rock Trivia and Tour Concierge service.

---

## 1. Completed & Pending Model Retirements

### OpenAI `gpt-5.4-nano` -> `gpt-6-luna` Migration (Completed)

- **Config Location**: `functions/constants.ts` (`OPENAI_MODEL`)
- **Status**: Migrated to `gpt-6-luna` ahead of `gpt-5.4-nano`'s **April 1, 2027** API shutdown.
- **Notes**: `reasoning_effort` is set to `'none'` for easy trivia and lyric grading, and `'low'` for medium/hard trivia to control latency and output token burn.

---

## 2. Model Reference Table

| Provider | Model Identifier | Role | Lifecycle / Retirement |
| --- | --- | --- | --- |
| Google | `gemini-3.5-flash-lite` | Primary First-Responder & Self-Router (`GEMINI_LIGHT_MODEL`: Working Man, Subdivisions mix, & Chat) | Released Jul 21, 2026; retires **Jul 21, 2027 or later** |
| Google | `gemini-helium` | Escalation Model (`GEMINI_MODEL`, `thinkingLevel: LOW`: The Professor tier, Subdivisions deep mix, escalated Chat, & moderation) | Active Gemini 4 efficiency tier (replaced `gemini-3.8-flash` Dec 2026) |
| Google | `gemini-3.8-flash` | Former Escalation Model | Released Sep 2, 2026; retires **Sep 2, 2027 or later** |
| Google | `gemini-3.7-flash` | Former Live Provider | Retired Oct 2026 (auto-redirected to 3.8 Flash) |
| OpenAI | `gpt-6-luna` | Secondary / Fallback Provider (`OPENAI_MODEL`) | Active GPT-6 lightweight tier (replaced `gpt-5.4-nano` Dec 2026) |
| OpenAI | `gpt-5.4-nano` | Former Secondary / Fallback Provider | Retires **April 1, 2027** (migrated to `gpt-6-luna`) |
| OpenAI | `gpt-4.1-mini` | Legacy benchmark reference | Retires **January 14, 2027** |

---

## 3. Maintenance Procedure

When updating the OpenAI model:

1. Update the constant in `functions/constants.ts`:

   ```typescript
   export const OPENAI_MODEL = '<new-model-id>';
   ```

2. Run local tests and build verification:

   ```bash
   npm run build
   ```

3. Commit and deploy:

   ```bash
   git commit -m ":wrench: config: update OPENAI_MODEL to <new-model-id>"
   git push origin main
   npm run pages:deploy
   ```
