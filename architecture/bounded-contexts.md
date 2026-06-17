# Bounded Contexts

## CRM Context

Responsibilities:

* Lead Management
* Contact Management
* Account Management
* Opportunity Management

Owned Entities:

* Lead
* Contact
* Account
* Opportunity

Published Events:

* LeadCreated
* LeadUpdated
* LeadConverted
* OpportunityCreated

Consumes Events:

* QuoteCreated
* SalesOrderCreated

---

## Sales Context

Responsibilities:

* Quote Management
* Quote Approval
* Sales Order Management

Owned Entities:

* Quote
* QuoteItem
* SalesOrder

Published Events:

* QuoteCreated
* QuoteApproved
* QuoteRejected
* SalesOrderCreated

Consumes Events:

* LeadConverted
* InventoryReserved

---

## Inventory Context

Responsibilities:

* Stock Visibility
* Reservation
* Allocation

Owned Entities:

* Inventory
* InventoryReservation

Published Events:

* InventoryReserved
* InventoryReleased
* InventoryShortageDetected

Consumes Events:

* QuoteApproved
* SalesOrderCreated

---

## Procurement Context

Responsibilities:

* Vendor Selection
* Purchase Order Creation
* Delivery Tracking

Owned Entities:

* PurchaseOrder
* Vendor

Published Events:

* PurchaseOrderCreated
* PurchaseOrderApproved
* GoodsReceived

Consumes Events:

* InventoryShortageDetected

---

## Finance Context

Responsibilities:

* Invoice Validation
* Three Way Match
* Payment Execution

Owned Entities:

* Invoice
* Payment
* MatchResult

Published Events:

* ThreeWayMatchPassed
* ThreeWayMatchFailed
* PaymentExecuted

Consumes Events:

* GoodsReceived
* PurchaseOrderApproved

---

## AI Context

Responsibilities:

* Planning
* Retrieval
* Skill Execution
* Evaluation

Owned Entities:

* WorkflowExecution
* SkillExecution
* RetrievalResult

Published Events:

* PlanGenerated
* SkillExecuted
* EvaluationCompleted
