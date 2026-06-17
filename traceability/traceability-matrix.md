# Enterprise Specification Traceability Matrix

This canonical matrix provides deterministic mappings between functional requirements, declarative execution skills, interface specifications, and automation task backlogs for the software factory engine.

| Requirement ID | Module / Domain | Mapped Skill Manifest | Interface Contract / Spec | Active Backlog Task |
| :--- | :--- | :--- | :--- | :--- |
| **REQ-101** | Sales / Quoting | `skills/sales/create_quote.yaml` | `contracts/quote-api.yaml` | `tasks/T001.md` |
| **REQ-102** | Sales / Quoting | `skills/sales/approve_quote.yaml` | `contracts/quote-api.yaml` | `tasks/T002.md` |
| **REQ-103** | Sales / Orders | `skills/sales/create_sales_order.yaml` | `contracts/sales-order-api.yaml` | `tasks/T003.md` |
| **REQ-201** | Inventory / Stock | `skills/inventory/read_inventory.yaml` | `contracts/quote-api.yaml` | `tasks/T004.md` |
| **REQ-202** | Inventory / Stock | `skills/inventory/read_pricing.yaml` | `contracts/quote-api.yaml` | `tasks/T004.md` |
| **REQ-301** | Procurement | `skills/procurement/create_supplier_po.yaml` | `contracts/payment-api.yaml` | `tasks/T005.md` |
| **REQ-401** | Finance / AP | `skills/finance/three_way_match.yaml` | `contracts/payment-api.yaml` | `tasks/T006.md` |
| **REQ-402** | Finance / AP | `skills/finance/execute_payment.yaml` | `contracts/payment-api.yaml` | `tasks/T006.md` |
| **REQ-501** | CRM / Accounts | `skills/crm/resolve_account_contact.yaml` | `contracts/quote-api.yaml` | `tasks/T001.md` |

---

## Verification Traceability Rules
1. **Dynamic Resolution**: The discovery loader matching string `(REQ-\d+)` within any task file must find an entry in this matrix to parse sub-dependency skill manifests.
2. **Compilation Gating**: Changes to any skill schema block require re-evaluation of all downstream dependent tasks across this topological network.