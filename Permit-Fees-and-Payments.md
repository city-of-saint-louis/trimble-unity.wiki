Part of the [[Maintain Usage Guide|Maintain-Usage-Guide]]. Fees on a Trimble Unity Permit case are what the applicant owes; payments record money received against them. This page reads a case's fees and balance, adds fees, and records payments, including paying several fees on one receipt, voiding, deleting and refunding.

> **Recording, not charging.** These endpoints record in Permit a payment that was taken somewhere else: at a cashier's window, or by your payment processor after it confirmed the charge. They do not charge a card or move money. Call them only after the money has actually been received, and keep your processor's transaction ID in `ReferenceInfo` so the two can be reconciled.

> **Tested live on 2026-12-19.** Every flow on this page was run against the City's sandbox with release 1.3.0, on disposable `TU-TEST` cases that were deleted afterwards. The "Observed" notes record what the sandbox did, including several behaviors the contract does not mention. The functions `ensureDefaultFees`, `getCaseBalance`, `getTenderType`, `payFeesInFull`, `payBalanceOnline`, `findPaymentsByReference` and `recordOnlinePayment` were copied from this page and run as written: they recorded a $190 balance on one receipt, refused a mismatched charge and an unknown tender, recognized the second call as a duplicate, and downloaded a valid receipt PDF. The sandbox template has one fee (`TUTFEE`, $150) and no tender types until the test created one, so check the same behaviors on your own templates and tender types. None of these endpoints has a helper module; the examples use the generated methods and `callNamed` from [[Calling Generated Endpoints|Maintain-Calling-Generated-Endpoints]].

## The pieces

| Thing | ID | Comes from |
| --- | --- | --- |
| Fee kind | `FeeSetupId` | Permit's fee setup: `API.Pll.FeeSetup.All()`, or `template.fees` from `permit.getTemplateDefaults` |
| Fee on a case | `CaFeeId` | `API.Pll.CaseFees.ByCaObjectId(caObjectId)` |
| Tender type (cash, check, card…) | `TenderTypeId`, code `TenderType` | `API.Pll.TenderType.All()` |
| Payment | `CaPaymentId` | `API.Pll.CasePayment.ByCaObjectId(caObjectId)` |
| Receipt | `CaReceiptId` | What `MakePayment` resolves with, and on each payment it made |

People fields (`ReceivedBy`, `VoidedBy`) hold a Maintain employee SID. For the integration login, `tu.maintain.employee.current()` resolves with `Value.EmployeeSid`; Permit fills `VoidedBy` with it automatically.

## Read a case's fees and balance

```js
// WaiveFee came back as the string 'false' on the sandbox, not 'N'; accept either convention.
const isYes = value => value === 'Y' || value === 'true' || value === true

async function getCaseBalance(caObjectId) {
  const [{ Value: fees }, { Value: payments }] = await Promise.all([
    tu.maintain.API.Pll.CaseFees.ByCaObjectId(caObjectId),
    tu.maintain.API.Pll.CasePayment.ByCaObjectId(caObjectId)
  ])

  const toCents = dollars => Math.round((dollars ?? 0) * 100)
  const lines = (fees ?? []).map(fee => ({
    caFeeId: fee.CaFeeId,
    code: fee.FeeCode,
    description: fee.FeeDesc,
    amountCents: toCents(fee.Amount),
    paidCents: toCents(fee.PaymentAmount),
    dueCents: toCents(fee.Amount) - toCents(fee.PaymentAmount),
    waived: isYes(fee.WaiveFee)
  }))

  return {
    lines,
    totalDueCents: lines.filter(line => !line.waived && line.dueCents > 0).reduce((sum, line) => sum + line.dueCents, 0),
    payments: (payments ?? []).filter(payment => payment.Voided !== 'Y')
  }
}
```

Working in cents avoids floating-point drift; divide by 100 for display and for the API.

Each fee has `CaFeeId`, `FeeSetupId`, `FeeCode`, `FeeDesc`, `Amount`, `PaymentAmount`, `Rate`, `Quantity`, `Factor`, `AccountCode`, `CustFeeSeq`, and the flags `WaiveFee`, `Invoiced`, `AutoRecalculate` and `LockOnPayment`.

Observed:

- `PaymentAmount` is the total of the fee's payments that are not voided, less refunds. Recording, voiding, deleting and refunding a payment all update it straight away, so `Amount - PaymentAmount` is the amount still due.
- `PaymentAmount` can be **more** than `Amount` (see [overpayment](#makepayment)), so treat a negative "due" as a credit, not as zero.
- `CustFeeSeq` was `0` on every fee read.
- A fee added without an amount reads back with `Amount: 0`, not `null`.

Each payment has `CaPaymentId`, `CaFeeId`, `PaymentAmount`, `PaymentDate`, `DateReceived`, `TenderType`, `TenderTypeId`, `ReferenceInfo`, `CaReceiptId`, `CustFeeSeq`, `Voided`, `VoidedBy` and `DateVoided`.

`API.Pll.CaseFees.Search` and `CasePayment.Search` filter across cases (by fee code, payment amount, tender type and so on) and return IDs; `SearchObject` returns the records.

## Add fees

### The template's default fees

`permit.submitCase` does not add fees, and on the sandbox Permit did not add the template's default fee either: a new case had none. `AddDefault` adds them:

```js
const { Value: addedFees } = await tu.maintain.API.Pll.CaseFees.AddDefault(busCaseId, caObjectId)
```

Observed: each call adds the defaults again, so calling it twice gave the case two copies of the fee. Check the case's fees first:

```js
async function ensureDefaultFees(busCaseId, caObjectId) {
  const { Value: fees } = await tu.maintain.API.Pll.CaseFees.ByCaObjectId(caObjectId)
  if ((fees ?? []).length > 0) {
    return fees
  }
  const { Value: added } = await tu.maintain.API.Pll.CaseFees.AddDefault(busCaseId, caObjectId)
  return added
}
```

The default fee came back with the fee setup's rate (`Rate: 150`, `Amount: 150`) and `AutoRecalculate: 'Y'`.

### One fee

`Add` needs the case and the fee kind (`FeeSetupId`). Pass `Amount` to set what is owed:

```js
const { Value: feeSetups } = await tu.maintain.API.Pll.FeeSetup.All()
const reinspection = feeSetups.find(fee => fee.FeeCode === 'REINSP') // your fee code

const { Value: added } = await callNamed(tu.maintain.API.Pll.CaseFees.Add, {
  CaObjectId: caObjectId,
  FeeSetupId: reinspection.FeeSetupId,
  Amount: 75,
  CommentText: 'Second reinspection, requested online'
})
// added: the new fee, with its CaFeeId
```

Observed, with the sandbox's fee setup:

| Inputs | Resulting fee |
| --- | --- |
| `Amount: 40` | `Amount` 40 |
| no amount inputs | `Amount` 0: Permit does **not** compute it from the fee setup |
| `Rate: 12.5, Quantity: 2` | `Rate` and `Amount` 150: the given rate and quantity were ignored and the fee setup's rate used |
| `Quantity: 3` | `Amount` 150, `Quantity` empty: ignored the same way |

So pass `Amount` whenever you know it. If your fee setup calculates from data details, have staff confirm how Permit calculates it before relying on `Rate` or `Quantity`.

### Remove a fee

```js
await tu.maintain.API.Pll.CaseFees.Delete(caFeeId)
```

Observed: a fee with any payment on it cannot be deleted. Permit refuses with `Cannot delete fees with existing payments. A payment exists for FeeID (…)`. Void or delete the payments first.

## Record a payment

There are two ways:

| | `CasePayment.Add` | `CasePayment.MakePayment` |
| --- | --- | --- |
| Pays | one fee, any amount | whole fees, in `CaFeeId` order, from one tender |
| Receipt | none | Permit creates a PDF receipt |
| Needs | the fee, tender type ID, amount, dates, `ReceivedBy` | the fees, a payer, a tender code, amount and `PaymentDate` |
| Resolves with | the payment record | the new receipt's `CaReceiptId` |
| Partial payment | yes | only by leaving whole fees out ([details](#makepayment)) |

`MakePayment` is what a cashier does in Permit, and the receipt is useful to the applicant. `Add` is the only way to record part of a fee.

### Look up the tender type

```js
async function getTenderType(code) {
  const { Value: tenderTypes } = await tu.maintain.API.Pll.TenderType.All()
  const match = (tenderTypes ?? []).find(tender => tender.TenderType === code)
  if (!match) {
    throw new Error(`No active tender type ${code}`)
  }
  return match // { TenderTypeId, TenderType, TenderDesc, OverPaymentFlag, ... }
}
```

`TenderType.All` returns only tender types that have not expired. Ask Permit staff which one online payments should use. Look it up before every `MakePayment`: an unknown code is not an error there (see below).

### `Add`: pay one fee

`Add` needs `CaFeeId`, `CaObjectId`, `CustFeeSeq`, `DateReceived`, `PaymentAmount`, `PaymentDate`, `ReceivedBy` and `TenderTypeId`:

```js
async function payOneFee(caObjectId, caFeeId, amount, tenderCode, processorReference) {
  const { lines } = await getCaseBalance(caObjectId)
  const fee = lines.find(line => line.caFeeId === caFeeId)
  if (!fee) {
    throw new Error(`Fee ${caFeeId} is not on case ${caObjectId}.`)
  }
  const amountCents = Math.round(amount * 100)
  if (amountCents <= 0 || amountCents > fee.dueCents) {
    throw new Error(`Payment ${amount} must be more than 0 and at most the ${fee.dueCents / 100} due.`)
  }

  const [{ Value: me }, tender] = await Promise.all([tu.maintain.employee.current(), getTenderType(tenderCode)])
  const now = new Date().toISOString()
  const { Value: payment } = await callNamed(tu.maintain.API.Pll.CasePayment.Add, {
    CaObjectId: caObjectId,
    CaFeeId: caFeeId,
    CustFeeSeq: 0,
    PaymentAmount: amountCents / 100,
    PaymentDate: now,
    DateReceived: now,
    ReceivedBy: me.EmployeeSid,
    TenderTypeId: tender.TenderTypeId,
    ReferenceInfo: processorReference,
    CommentText: 'Paid online'
  })
  return payment // includes CaPaymentId
}
```

Observed:

- `CustFeeSeq` is required by the contract, and `0` (what the fee reads back with) was accepted.
- A partial amount is accepted and reduces what is due.
- `Add` does not check the amount against what is due, so the check above is yours to make.
- The record `Add` resolves with has `TenderType: null`; reading the payment back shows the code.
- No receipt is created (`CaReceiptId: null`).

### `MakePayment`

`MakePayment` pays the listed fees from one tender and creates a receipt:

```js
async function payFeesInFull(caFeeIds, payer, tenderCode, amountCents, processorReference) {
  await getTenderType(tenderCode) // MakePayment ignores an unknown code instead of failing

  const { Value: caReceiptId } = await callNamed(tu.maintain.API.Pll.CasePayment.MakePayment, {
    CaFeeIds: caFeeIds,
    CaPayer: { Name: payer.name, Email: payer.email },
    TenderTypes: [{
      TenderTypeCode: tenderCode,
      TenderAmount: amountCents / 100,
      PaymentDate: new Date().toISOString(),
      ReferenceInfo: processorReference
    }]
  })
  if (caReceiptId == null) {
    throw new Error('MakePayment recorded nothing.')
  }
  return caReceiptId
}
```

Observed on the sandbox:

| Call | Result |
| --- | --- |
| Two fees, tender amount = their balance, payer, `PaymentDate` | One payment per fee, each for that fee's balance, all on one receipt. Resolves with the `CaReceiptId` |
| A fee that was partly paid, tender amount = what is left | Pays the remainder (for example 149 of 150 after an earlier `Add` of 1) |
| Two fees ($30, $20), tender amount 30 | Pays the first fee in full; the second is untouched |
| One fee ($20), tender amount 5 | HTTP 500: **a fee cannot be paid in part** |
| Two fees ($150, $40), tender amount 100 | HTTP 500, for the same reason |
| One fee ($20), tender amount 30, tender type with `OverPaymentFlag: 'N'` | Accepted: the fee shows `PaymentAmount` 30. Permit did not stop the overpayment |
| No `CaPayer` | HTTP 500. `CaPayer` with just `Name` and `Email` works |
| No `PaymentDate` on the tender | HTTP 500 |
| Two tenders (25 + 25) for two fees totalling 50 | HTTP 500: split tenders did not work |
| Unknown `TenderTypeCode` | Resolves with `null` and records nothing: **no error** |
| Fees already paid in full | HTTP 500 |

So, until your site shows otherwise:

- Send `CaPayer` and `PaymentDate` every time.
- Pay whole fees: set `TenderAmount` to exactly the balance of the fees you list. Check it yourself, because Permit accepts too much.
- Use one tender per call. For a split payment, call `MakePayment` once per tender, each covering whole fees, or record the pieces with `Add`.
- Treat a `null` result as a failure.

A payer's name and email are personal data. Send only what the receipt needs, and do not log them.

### Pay the balance online, safely

```js
async function payBalanceOnline(caObjectId, payer, tenderCode, processorReference, chargedCents) {
  const { lines, totalDueCents } = await getCaseBalance(caObjectId)
  const unpaid = lines.filter(line => line.dueCents > 0 && !line.waived)
  if (unpaid.length === 0) {
    return { alreadyPaid: true }
  }
  if (chargedCents !== totalDueCents) {
    throw new Error(`Charged ${chargedCents / 100} but ${totalDueCents / 100} is due; refusing to record a mismatched payment.`)
  }
  const caReceiptId = await payFeesInFull(unpaid.map(line => line.caFeeId), payer, tenderCode, chargedCents, processorReference)

  const after = await getCaseBalance(caObjectId)
  if (after.totalDueCents !== 0) {
    throw new Error(`Receipt ${caReceiptId} recorded, but ${after.totalDueCents / 100} is still due. Ask Permit staff to check the case.`)
  }
  return { caReceiptId }
}
```

Comparing what your processor charged with what Permit says is due catches a fee that changed between showing the balance and taking the payment.

### Don't record a payment twice

A timeout does not tell you whether the payment was saved. Before retrying, look for it by the reference you sent. `MakePayment` copies the tender's `ReferenceInfo` onto every payment it creates:

```js
async function findPaymentsByReference(caObjectId, processorReference) {
  const { Value: payments } = await tu.maintain.API.Pll.CasePayment.ByCaObjectId(caObjectId)
  return (payments ?? []).filter(payment => payment.ReferenceInfo === processorReference && payment.Voided !== 'Y')
}

async function recordOnlinePayment(caObjectId, payer, tenderCode, processorReference, chargedCents) {
  const existing = await findPaymentsByReference(caObjectId, processorReference)
  if (existing.length > 0) {
    return { alreadyRecorded: true, caReceiptId: existing[0].CaReceiptId }
  }
  return payBalanceOnline(caObjectId, payer, tenderCode, processorReference, chargedCents)
}
```

This relies on `ReferenceInfo` being unique per charge, which a processor's transaction ID is.

### The receipt

`MakePayment` resolves with the receipt's `CaReceiptId`, which is also on each payment it made. Read the receipt record, then download the PDF:

```js
const { Value: [receipt] } = await callNamed(tu.maintain.API.Pll.CaseReceipt.SearchObject, { CaReceiptId: caReceiptId })
// receipt: { CaReceiptId, ReceiptFileName, TotalAmountDue, TotalAmountTendered, AmountBalance, ... }

const { Value: file } = await tu.maintain.API.Pll.CasePayment.DownloadReceipt(receipt.ReceiptFileName)
// file: { Name: '….pdf', Content: '<base64>' }
const pdf = Buffer.from(file.Content, 'base64')
```

Observed: `DownloadReceipt` answers with the usual JSON envelope, not raw bytes. Its `Value.Name` adds `.pdf` to the file name, and `Value.Content` is the PDF, base64-encoded.

There is no endpoint to delete a receipt. A receipt stays even if its payments are voided or deleted.

## Void, delete or refund a payment

### Void

Voiding keeps the payment on record but stops it counting:

```js
const { Value: voided } = await callNamed(tu.maintain.API.Pll.CasePayment.Update, {
  CaPaymentId: caPaymentId,
  Voided: 'Y',
  CommentText: 'Voided: card charge reversed by processor'
})
// voided.Voided === 'Y', with VoidedBy and DateVoided filled in by Permit
```

Observed: `Voided: 'Y'` works, Permit sets `VoidedBy` (the integration login) and `DateVoided`, and the fee's `PaymentAmount` drops by the voided amount at once.

### Delete

```js
await tu.maintain.API.Pll.CasePayment.Delete(caPaymentId)
```

Observed: the payment disappears and the fee's `PaymentAmount` drops. Prefer voiding, which keeps the audit trail; `DeleteByCaObjectId` removes every payment on a case.

### Refund

```js
const { Value: refund } = await callNamed(tu.maintain.API.Pll.CasePaymentRefund.Add, {
  CaPaymentId: caPaymentId,
  RefundAmount: 50.00,
  Comments: 'Refund for cancelled reinspection'
})
// refund.CaPaymentRefundId
```

Observed: the refund is saved against the payment, and the fee's `PaymentAmount` drops by the refunded amount, so the fee shows that much due again. As with payments, this records a refund your processor or finance office has already made. `CasePaymentRefund.SearchObject` lists refunds and `Delete(caPaymentRefundId)` removes one (tested). The contract also has `Update(caPaymentRefundId, 'Y')` to void a refund, which was not tried.

## A worked example: an online "pay my permit fees" flow

1. The applicant enters their case number. Find the case (see [[Permit Workflow Tasks|Permit-Workflow-Tasks]] for an exact case-number lookup) and show the unpaid lines and `totalDueCents` from `getCaseBalance`.
2. Your payment processor charges `totalDueCents` and returns a transaction ID.
3. Call `recordOnlinePayment(caObjectId, payer, ONLINE_TENDER_CODE, transactionId, chargedCents)`.
4. If it rejects, do not charge again: alert Permit staff with the case number and transaction ID, and let a person reconcile it. `findPaymentsByReference` shows whether anything was recorded.
5. Download the receipt PDF and give it to the applicant.

## See also

- [[Permit Case Intake|Permit-Case-Intake]]
- [[Permit Workflow Tasks|Permit-Workflow-Tasks]]: some workflows wait for fees to be paid before the next task opens
- [[Permit Case Flags|Permit-Case-Flags]]
