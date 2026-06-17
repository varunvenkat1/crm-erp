# Agentic Operations Governance

## Runtime Execution Limits
* **Maximum Tool Call Depth:** An agent running inside the CRM can call a maximum of 5 tools sequentially before forcing a human-in-the-loop validation interrupt.
* **Token Throttling:** No single business process execution context may consume more than 50,000 tokens.

## Resilience & Fallbacks
* **LLM Timeouts:** Any runtime cognitive skill call must timeout at 12,000ms.
* **Degraded Graceful Performance:** If the primary LLM provider drops or times out, the system must fallback automatically to local/secondary inference mirrors without throwing a 500 error to the ERP interface.