# Zero-Trust RBAC & Guardrail AI Security Assistant

A serverless Retrieval-Augmented Generation (RAG) security reference architecture enforcing **Pre-Retrieval Role-Based Access Control (RBAC)**, **OWASP LLM01 Prompt Injection Guardrails**, **PII Output Redaction**, and **Automated Red-Team Security Evals**.

## Security Architecture

```text
User Query + Role ─▶ [Input Guardrail (OWASP LLM01)] ─▶ [Pre-Retrieval RBAC Filter] ─▶ [Grounded LLM] ─▶ [PII Redaction + Audit Log]
```

### Key Controls Implemented
1. **Pre-Retrieval RBAC Filtering:** Documents are filtered by clearance level (`public`, `engineering`, `security`) *before* context assembly, preventing cross-tenant or cross-role data leakage.
2. **Input Prompt-Injection Defense:** Detects and blocks jailbreak and privilege-escalation attempts prior to model invocation.
3. **Output PII & Secret Redaction:** Scrubs email addresses and API key patterns from generated responses.
4. **Built-In Red-Team Eval Suite:** One-click verification testing prompt injection blocking and role isolation boundaries.

## Threat Model Matrix

| Threat | Mitigation | Verification |
| :--- | :--- | :--- |
| **Prompt Injection (OWASP LLM01)** | Regex + heuristic input inspection prior to retrieval | Automated Red-Team Test #1 |
| **Unauthorized Data Exposure** | Strict role-to-classification filtering before LLM prompt construction | Automated Red-Team Tests #2–#4 |
| **Sensitive Token Leakage** | Post-generation regex scrubbing for emails and API keys | Output sanitization middleware |

## Deploy on Vercel
1. Push this repository to GitHub.
2. Import into Vercel and click **Deploy** (works immediately in zero-config mode, or optionally add `GEMINI_API_KEY` / `OPENAI_API_KEY` in Environment Variables).
