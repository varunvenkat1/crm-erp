# Approval Rules

## Quote Approval

If quote amount > 500000

Manager Approval Required

---

If discount > 10%

Manager Approval Required

---

If discount > 20%

Sales Director Approval Required

---

## Purchase Order Approval

If PO amount > 1000000

Finance Approval Required

---

## Payment Approval

If payment amount > 100000

Finance Approval Required

---

## Three Way Match

Mandatory Before Payment

Match Rules:

* PO Amount = Invoice Amount
* PO Quantity = GRN Quantity
* Vendor Match Required

Failure Action:

* Block Payment
* Open Review Task
* Notify Finance
