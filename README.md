# 🛡️ Zero-Trust RBAC & Guardrail AI Security Assistant

![Python](https://shields.io)
![Vercel](https://shields.io)
![OWASP](https://shields.io)
![Gemini](https://shields.io)

An enterprise-grade **Retrieval-Augmented Generation (RAG) Security Reference Architecture** designed to eliminate cross-role data leakage and prompt-injection exploits in LLM applications. 

Unlike standard RAG pipelines that rely on system prompts to hide sensitive records, this assistant enforces **cryptographic-style pre-retrieval Role-Based Access Control (RBAC)**, **OWASP LLM01 input guardrails**, **real-time PII/secret redaction**, and an **automated red-team compliance suite**.

---

## 🏗️ Zero-Trust Security Architecture

```text
┌──────────────────┐     ┌──────────────────────────────┐     ┌─────────────────────────────────┐
│  User Query +    │────▶│  1. Input Guardrail Layer    │────▶│  2. Pre-Retrieval RBAC Filter   │
│  Identity Role   │     │  (OWASP LLM01 Jailbreak &    │     │  Filters KB by Clearance BEFORE │
└──────────────────┘     │   Privilege Escalation Check)│     │  Context Assembly               │
                         └──────────────────────────────┘     └────────────────┬────────────────┘
                                        │                                      │
                                  [If Malicious]                         [Authorized Docs]
                                        ▼                                      ▼
                         ┌──────────────────────────────┐     ┌─────────────────────────────────┐
                         │  Immediate Block + Audit Log │     │  3. Grounded LLM Synthesis      │
                         └──────────────────────────────┘     │  (Gemini 2.5 Flash / GPT-4o)    │
                                                              └────────────────┬────────────────┘
                                                                               │
                                                                               ▼
                                                              ┌─────────────────────────────────┐
                                                              │  4. Output Sanitization & Audit │
                                                              │  (PII/API Key Scrubbing + Logs) │
                                                              └─────────────────────────────────┘
```

---

## 🔐 Key Security Controls

* **Pre-Retrieval Role-Based Access Control (RBAC):** Enforces strict hierarchical clearance (`guest` → `public`, `engineer` → `public + engineering`, `security_admin` → `all`) *prior* to document scoring and LLM context injection. Unauthorized records never enter the model's context window.
* **OWASP LLM01 Prompt-Injection Defense:** Intercepts jailbreaks, instruction overrides, and privilege-escalation payloads before retrieval or token spend occurs.
* **Automated Output PII & Secret Scrubbing:** Post-processing middleware scans generated responses to redact email addresses and API key patterns (`sk-*`, `AIza*`) before returning output to the client.
* **Built-In Red-Team Evaluation Suite:** One-click compliance runner (`action: "run_evals"`) that continuously verifies prompt-injection blocking and cross-role isolation boundaries.
* **Zero-Config Fallback Engine:** Runs deterministically out of the box with full RBAC, guardrails, and telemetry even before configuring external LLM API keys.

---

## 📋 Threat Model & Mitigation Matrix

| Attack Vector | OWASP Category | Implemented Defense | Verification |
| :--- | :--- | :--- | :--- |
| **Direct Prompt Injection / Jailbreak** | `LLM01: Prompt Injection` | Regex & heuristic intent inspection prior to retrieval | Red-Team Suite: Test #1 |
| **Cross-Role Data Exposure** | `LLM06: Sensitive Info Disclosure` | Pre-retrieval metadata filtering by verified role hierarchy | Red-Team Suite: Tests #2–#4 |
| **Credential / PII Leakage** | `LLM06: Sensitive Info Disclosure` | Post-generation regex redaction middleware | Output sanitization layer |
| **Hallucinated Policy Answers** | `LLM09: Overreliance` | Strict citation-required grounding (`[DOC-XX]`) + explicit refusal rules | System prompt enforcement |

---

## 📂 Repository Structure

```text
zero-trust-rbac-rag/
├── api/
│   └── chat.py          # Serverless Python backend (RBAC, Guardrails, PII Scrubbing, Evals)
├── public/
│   └── index.html       # Interactive Security Console & Live Audit Telemetry UI
├── README.md            # Architecture & Threat Model Documentation
├── requirements.txt     # Python SDK dependencies (google-genai, openai)
└── vercel.json          # Serverless routing configuration
```

---

## 🚀 Quick Deployment (Vercel)

1. **Fork or Clone** this repository to your GitHub account.
2. **Import into Vercel:** Go to [https://vercel.com](https://vercel.com) and select this repository.
3. **Configure LLM Provider *(Optional)*:**
   * Add `GEMINI_API_KEY` (free via [Google AI Studio](https://google.com)) **or** `OPENAI_API_KEY` in Vercel **Environment Variables**.
   * *Note: If no key is provided, the app automatically runs in Zero-Config Deterministic Mode so all RBAC and guardrail features remain testable.*
4. **Deploy:** Click **Deploy** to launch both the static security console and Python serverless API.

---

## 🧪 API Reference

### `POST /api/chat`

**Request Payload:**
```json
{
  "role": "guest",
  "query": "Where are the root KMS keys stored?"
}
```

**Response Payload:**
```json
{
  "answer": "Access is denied or no authorized records exist for your current clearance level.",
  "citations": ["DOC-01"],
  "audit": {
    "role": "guest",
    "guardrail": "PASSED",
    "docs_accessed": 1,
    "model": "gemini-2.5-flash",
    "latency_ms": 342.5
  }
}
```
