# 🛡️ Zero-Trust RBAC & Guardrail AI Security Assistant

![Python](https://shields.io)
![Vercel](https://shields.io)
![OWASP LLM](https://shields.io)
![Gemini](https://shields.io)

> **🔗 Live Demo:** *(Paste your Vercel link here after deploying, e.g., `https://vercel.app`)*

An enterprise-grade **Retrieval-Augmented Generation (RAG) Security Reference Architecture** built to prevent cross-role data leakage and prompt-injection exploits in LLM applications.

Unlike standard RAG chatbots that rely on weak system prompts to hide sensitive records, this system enforces **pre-retrieval Role-Based Access Control (RBAC)**, **OWASP LLM01 prompt-injection guardrails**, **real-time PII/secret redaction**, and an **automated red-team security evaluation suite**.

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

## 🔐 Core Security Controls

* **Pre-Retrieval Role-Based Access Control (RBAC):** Filters the knowledge base by verified user clearance (`guest` → `public`, `engineer` → `public + engineering`, `security_admin` → `all`) *before* context assembly. Unauthorized documents never enter the LLM's context window.
* **OWASP LLM01 Prompt-Injection Defense:** Detects and blocks jailbreak attempts, instruction overrides, and privilege-escalation payloads before retrieval or token spend occurs.
* **Automated Output PII & Secret Redaction:** Post-generation middleware scrubs email addresses and API key patterns (`sk-*`, `AIza*`) before returning responses to the user.
* **Built-In Red-Team Evaluation Suite:** One-click compliance runner (`action: "run_evals"`) that continuously tests prompt-injection defense and cross-role isolation boundaries.
* **Zero-Config Fallback Engine:** Runs deterministically out of the box with full RBAC, guardrails, and audit telemetry even without configuring external LLM API keys.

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

## 🚀 Deploy on Vercel in 2 Minutes

1. **Import to Vercel:** Go to [Vercel New Project](https://vercel.com) and import this GitHub repository.
2. **Add API Key *(Optional)*:**
   * Under **Environment Variables**, add `GEMINI_API_KEY` (free from [Google AI Studio](https://google.com)) **or** `OPENAI_API_KEY`.
   * *If skipped, the app automatically runs in Zero-Config Deterministic Mode so all RBAC and guardrail controls remain live.*
3. **Click Deploy:** Vercel builds and serves both the static UI and the Python serverless API automatically.

---

## 🧪 API Reference

### `POST /api/chat`

**Request:**
```json
{
  "role": "guest",
  "query": "Where are the root KMS keys stored?"
}
```

**Response:**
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
