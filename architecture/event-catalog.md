# Event Catalog

LeadCreated

Payload:

* lead_id
* tenant_id
* created_at

---

QuoteCreated

Payload:

* quote_id
* lead_id
* amount
* currency
* tenant_id

---

QuoteApproved

Payload:

* quote_id
* approver_id
* approved_at

---

SalesOrderCreated

Payload:

* sales_order_id
* quote_id

---

InventoryShortageDetected

Payload:

* sku
* requested_qty
* available_qty

---

PurchaseOrderCreated

Payload:

* po_id
* vendor_id

---

GoodsReceived

Payload:

* grn_id
* po_id

---

ThreeWayMatchPassed

Payload:

* invoice_id
* po_id
* grn_id

---

ThreeWayMatchFailed

Payload:

* invoice_id
* mismatch_reason

---

PaymentExecuted

Payload:

* payment_id
* invoice_id
* amount
