# SKILLS.md — Email-to-Cash AI Orchestration Rules

## 1. Global Execution Rules & Security Guardrails
* **Enforced State Isolation**: Under no circumstances shall an LLM or autonomous Planner execute direct database writes, mutations, or direct ERP/CRM state overrides. 
* **Atomic Skill Execution**: State adjustments are bound exclusively to registered declarative skill manifests (`/skills/**/*.yaml`).
* **Input Hydration & Validation**: All incoming agent tokens must pass structural formatting validation via Pydantic v2 schemas against explicit OpenAPI/AsyncAPI contract targets before processing.
* **Deterministic Financial Tracks**: All calculations, pricing, matching metrics, and payment routing rules are decoupled from probabilistic weights. LLMs suggest or formulate parameters; deterministic business logic validates them.
* **Human-in-the-Loop (HITL) Gates**: High-risk milestones (such as Quote Discounts > 10%, Quote Values > $500,000, Procurement Loops, or Treasury Payments > $100,000) will contextually pause the engine, persisting execution state into short-term memory while awaiting a cryptographically signed marker from an approved identity provider.

---

## 2. End-to-End Orchestration State Machine
The transaction router moves sequentially through transactional zones. If unexpected criteria manifest (e.g., stock shortfalls, missing accounts, or unapproved counter-parties), the state machine switches tracks into deterministic remediation branches.
### Core Skill Routing Registry

| Seq | Core Skill Identifier | Target Domain Namespace | Invocation Paradigm | Mutated State Space / Output Target |
| :--- | :--- | :--- | :--- | :--- |
| **1** | `resolve_account_contact` | `crm.account` / `crm.contact` | Hybrid Model Inference | Returns validated `account_id` and `contact_id`. Traverses to Node 2 on failure. |
| **2** | `create_lead` | `crm.lead` | Probabilistic Formulation | Records inbound unverified corporate identifiers into active CRM pipelines. |
| **3** | `convert_lead` | `crm.lead` / `crm.account` | Deterministic State Change | Upgrades target metadata context into concrete operational accounts. |
| **4** | `create_opportunity` | `crm.opportunity` | Probabilistic Formulation | Flags pipeline estimation matrices and links target deal size to account context. |
| **5** | `read_inventory` | `inventory.stock` | Pure Functional / API Call | Evaluates localized on-hand balances across regional distribution networks. |
| **6** | `read_pricing` | `sales.pricing` | Pure Functional / API Call | Extracts context-sensitive contractual discount structures. |
| **7** | `create_quote` | `sales.quote` | Mixed / Policy Loop | Combines pricing tiers and item profiles into a formal customer quotation document. |
| **8** | `approve_quote` | `sales.quote` | HITL / Rule Gate | Pauses state execution to request supervisor approval if discount > 10% or total > $500,000. |
| **9** | `create_sales_order` | `sales.sales_order` | Pure Functional / API Call | Converts quotation structures into verified operational fulfillment orders. |
| **10** | `reserve_inventory` | `inventory.stock` | Deterministic State Change | Hard-allocates physical inventory blocks against an active sales order sequence. |
| **11** | `create_supplier_po` | `procurement.po` | Mixed / Policy Loop | Generates replenishing purchase requisitions pointing to the best historical vendor. |
| **12** | `track_delivery` | `procurement.tracking` | Pure Functional / API Call | Integrates external tracking data to update estimated shipping arrival windows. |
| **13** | `three_way_match` | `finance.match` | Rule Assertion Block | Asserts equality condition: PO Order Quantity == GRN Unit Count == Invoice Balance. |
| **14** | `execute_payment` | `finance.payment` | HITL / Ledger Write | Emits final outbound clearing events. Enforces HITL step if value > $100,000. |

---

## 3. Operations, Observability, & FinOps Telemetry
* **Distributed Logging Standard**: Every execution step must accept, process, and forward a structured context schema containing `trace_id`, `span_id`, and `tenant_id`.
* **Telemetry Payload Template**:
```json
{
  "trace_id": "string-uuid-v4",
  "span_id": "string-uuid-v4",
  "tenant_id": "enterprise-client-namespace",
  "skill_metadata": {
    "name": "three_way_match",
    "version": "1.0",
    "latency_ms": 42.15
  },
  "finops_accounting": {
    "token_cost_usd": 0.0000,
    "graph_traversal_cost_usd": 0.0012,
    "vector_query_cost_usd": 0.0005,
    "aggregate_cost_usd": 0.0017
  },
  "execution_health": {
    "success": true,
    "retry_count": 0,
    "fallback_triggered": false
  }
}