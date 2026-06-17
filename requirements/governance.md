# System Governance and Operational Guardrails

- Execution Protocol Only YAML-registered skills are permitted for deployment execution. Direct, raw, unstructured system shell calls are strictly forbidden.
- Input Sanitization Multi-layer semantic schemas must validate all inbound event payloads before processing.
- Audit Trails Irreversible, append-only logs tracking `timestamp`, `tenant_id`, `user_id`, `agent_id`, `skill_id`, `input_hash`, `output_hash`.
- Financial Enforcement Every payment execution or supplier PO dispatch above $100,000 USD requires a cryptographic multi-signature approval token.