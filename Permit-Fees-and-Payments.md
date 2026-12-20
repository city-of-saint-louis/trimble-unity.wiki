Part of the [[Maintain Usage Guide|Maintain-Usage-Guide]]. Fees on a Trimble Unity Permit case are what the applicant owes; payments record money received against them. This page reads a case's fees and balance, adds fees, and records payments, including paying several fees on one receipt, voiding a payment and refunding one.

> **Recording, not charging.** These endpoints record in Permit a payment that was taken somewhere else: at a cashier's window, or by your payment processor after it confirmed the charge. They do not charge a card or move money. Call them only after the money has actually been received, and keep your processor's transaction ID in `ReferenceInfo` so the two can be reconciled.

> **What has been checked.** The inputs come from Trimble's contracts in `test/contracts/maintain/pll-case-fees.openapi.json`, `pll-case-payment.openapi.json`, `pll-case-payment-refund.openapi.json`, `pll-fee-setup.openapi.json` and `pll-tender-type.openapi.json`. The live contract tests confirmed the reads (`CaseFees/ByCaObjectId`, `CasePayment/ByCaObjectId`, `FeeSetup/All`, `TenderType/All`) against the City's sandbox. The writes were called only with a case that does not exist, and were refused or gave HTTP 500 as expected, so no fee or payment has been recorded end to end through the wrapper yet. Try every flow on a sandbox case first, and have Permit staff check the result. None of these endpoints has a helper module; the examples use the generated methods and `callNamed` from [[Calling Generated Endpoints|Maintain-Calling-Generated-Endpoints]].

## The pieces

| Thing | ID | Comes from |
| --- | --- | --- |
| Fee kind | `FeeSetupId` | Permit's fee setup: `API.Pll.FeeSetup.All()`, or `template.fees` from `permit.getTemplateDefaults` |
| Fee on a case | `CaFeeId` (and `CustFeeSeq`) | `API.Pll.CaseFees.ByCaObjectId(caObjectId)` |
| Tender type (cash, check, card…) | `TenderTypeId`, code `TenderType` | `API.Pll.TenderType.All()` |
| Payment | `CaPaymentId` | `API.Pll.CasePayment.ByCaObjectId(caObjectId)` |
| Receipt | `CaReceiptId` | Set on payments made through `MakePayment` |

People fields (`ReceivedBy`, `VoidedBy`) hold a Maintain employee SID. For the integration login, `tu.maintain.employee.current()` resolves with `Value.EmployeeSid`.

## Read a case's fees and balance

```js
async function getCaseBalance(caObjectId) {
  const [{ Value: fees }, { Value: payments }] = await Promise.all([
    tu.maintain.API.Pll.CaseFees.ByCaObjectId(caObjectId),
    tu.maintain.API.Pll.CasePayment.ByCaObjectId(caObjectId)
  ])

  const lines = (fees ?? []).map(fee => {
    const amount = fee.Amount ?? 0
    const paid = fee.PaymentAmount ?? 0
    return {
      caFeeId: fee.CaFeeId,
      custFeeSeq: fee.CustFeeSeq,
      code: fee.FeeCode,
      description: fee.FeeDesc,
      amount,
      paid,
      due: Math.round((amount - paid) * 100) / 100,
      waived: fee.WaiveFee === 'Y',
      invoiced: fee.Invoiced === 'Y'
    }
  })

  return {
    lines,
    totalDue: Math.round(lines.filter(line => !line.waived).reduce((sum, line) => sum + line.due, 0) * 100) / 100,
    payments: (payments ?? []).filter(payment => payment.Voided !== 'Y')
  }
}
```

Each fee has `CaFeeId`, `CustFeeSeq`, `FeeSetupId`, `FeeCode`, `FeeDesc`, `Amount`, `PaymentAmount` (paid so far), `Rate`, `Quantity`, `Factor`, `AccountCode`, and the flags `WaiveFee`, `Invoiced`, `AutoRecalculate` and `LockOnPayment` (`'Y'` or `'N'`). The contract has no "amount due" field, so the function works it out from `Amount` and `PaymentAmount`. Compare its result with what Permit shows for one of your cases before relying on it, in particular for waived fees and credits.

Each payment has `CaPaymentId`, `CaFeeId`, `PaymentAmount`, `PaymentDate`, `DateReceived`, `TenderType`, `ReferenceInfo`, `CaReceiptId` and `Voided`.

Amounts are numbers in dollars. Round to cents as above, or work in integer cents, to avoid floating-point drift.

`API.Pll.CaseFees.Search` and `CasePayment.Search` filter across cases (by fee code, payment amount, tender type and so on) and return IDs.

## Add fees

### The template's default fees

`AddDefault` adds every default fee of the case's template. `permit.submitCase` makes no fee calls of its own, so if a new case has no fees, call this after creating it:

```js
const { Value: addedFees } = await tu.maintain.API.Pll.CaseFees.AddDefault(busCaseId, caObjectId)
```

Check the case's fees first: calling it twice adds the defaults twice.

### One fee

`Add` needs the case and the fee kind. With no amount, Permit computes it from the fee setup; give `Amount`, or `Rate` and `Quantity`, to set it:

```js
const { Value: fees } = await tu.maintain.API.Pll.FeeSetup.All()
const reinspection = fees.find(fee => fee.FeeCode === 'REINSP') // your fee code

const { Value: added } = await callNamed(tu.maintain.API.Pll.CaseFees.Add, {
  CaObjectId: caObjectId,
  FeeSetupId: reinspection.FeeSetupId,
  Quantity: 1,
  CommentText: 'Second reinspection, requested online'
})
// added: the new fee, with its CaFeeId and CustFeeSeq
```

Other inputs: `FeeTypeId`, `Factor`, `AutoRecalculate` and `Invoiced` (`'Y'`/`'N'`). Remove a fee with `API.Pll.CaseFees.Delete(caFeeId)`; a fee with payments on it may be locked (`LockOnPayment`).

## Record a payment

There are two ways. Pick one per integration and use it consistently.

| | `CasePayment.Add` | `CasePayment.MakePayment` |
| --- | --- | --- |
| Pays | one fee, one tender | several fees and deposits, split across one or more tenders |
| Receipt | none, unless you pass an existing `CaReceiptId` | Permit creates one |
| Payer details | none | name, address, email, phone on the receipt |
| Returns | the payment record | a number the contract does not name (most likely the receipt ID) |

`MakePayment` matches what a cashier does in Permit, so it is the better fit for "pay the balance online". `Add` suits recording one known payment against one fee.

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

`TenderType.All` returns only tender types that have not expired. Ask Permit staff which one online payments should use; `OverPaymentFlag` says whether it accepts more than is due.

### Pay one fee with `Add`

`Add` needs `CaFeeId`, `CaObjectId`, `CustFeeSeq` (from the fee), `DateReceived`, `PaymentAmount`, `PaymentDate`, `ReceivedBy` and `TenderTypeId`:

```js
async function payOneFee(caObjectId, caFeeId, amount, tenderCode, processorReference) {
  const { lines } = await getCaseBalance(caObjectId)
  const fee = lines.find(line => line.caFeeId === caFeeId)
  if (!fee) {
    throw new Error(`Fee ${caFeeId} is not on case ${caObjectId}.`)
  }
  if (amount <= 0 || amount > fee.due) {
    throw new Error(`Payment ${amount} must be more than 0 and at most the ${fee.due} due.`)
  }

  const [{ Value: me }, tender] = await Promise.all([tu.maintain.employee.current(), getTenderType(tenderCode)])
  const now = new Date().toISOString()
  const { Value: payment } = await callNamed(tu.maintain.API.Pll.CasePayment.Add, {
    CaObjectId: caObjectId,
    CaFeeId: caFeeId,
    CustFeeSeq: fee.custFeeSeq,
    PaymentAmount: amount,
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

### Pay the balance with `MakePayment`

`MakePayment` takes the fees to pay, the payer, and how the money was tendered. Every input is optional in the contract, but a payment needs `CaFeeIds` (or `CaDepositIds`) and at least one tender:

```js
async function payBalance(caObjectId, payer, tenderCode, processorReference, amountCharged) {
  const { lines, totalDue } = await getCaseBalance(caObjectId)
  const unpaid = lines.filter(line => line.due > 0 && !line.waived)
  if (unpaid.length === 0) {
    return null
  }
  if (Math.abs(amountCharged - totalDue) > 0.005) {
    throw new Error(`Charged ${amountCharged} but ${totalDue} is due; refusing to record a mismatched payment.`)
  }

  const { Value: result } = await callNamed(tu.maintain.API.Pll.CasePayment.MakePayment, {
    CaFeeIds: unpaid.map(line => line.caFeeId),
    CaPayer: {
      Name: payer.name,
      Email: payer.email,
      AddressLine1: payer.addressLine1,
      CityName: payer.city,
      StateCode: payer.state,
      ZipCode: payer.zip
    },
    TenderTypes: [{
      TenderTypeCode: tenderCode,       // the tender type's code, e.g. from TenderType.All
      TenderAmount: amountCharged,
      PaymentDate: new Date().toISOString(),
      ReferenceInfo: processorReference
    }]
  })
  return result
}
```

Things to know:

- **Check the amount before calling.** Comparing what your processor charged with what Permit says is due catches a fee that changed between showing the balance and taking the payment. The contract does not say how `MakePayment` spreads a partial amount across fees, so pay in full unless Permit staff have confirmed how partial payments behave.
- **Split tenders:** pass several entries in `TenderTypes`, for example part check and part cash. Their `TenderAmount`s should add up to the amount being paid.
- **Payer details are personal data.** Send only what the receipt needs, and do not log them.
- **Read back afterwards.** `MakePayment` resolves with a single number. Read `CasePayment.ByCaObjectId` to get the new payments and their `CaReceiptId`, and confirm the balance is now 0.

### Don't record a payment twice

A timeout does not tell you whether the payment was saved. Before retrying, look for it by the reference you sent:

```js
async function findPaymentByReference(caObjectId, processorReference) {
  const { Value: payments } = await tu.maintain.API.Pll.CasePayment.ByCaObjectId(caObjectId)
  return (payments ?? []).filter(payment => payment.ReferenceInfo === processorReference && payment.Voided !== 'Y')
}

async function recordOnlinePayment(caObjectId, payer, tenderCode, processorReference, amountCharged) {
  const existing = await findPaymentByReference(caObjectId, processorReference)
  if (existing.length > 0) {
    return { alreadyRecorded: true, payments: existing }
  }
  await payBalance(caObjectId, payer, tenderCode, processorReference, amountCharged)
  return { alreadyRecorded: false, payments: await findPaymentByReference(caObjectId, processorReference) }
}
```

This relies on `ReferenceInfo` being unique per charge, which a processor's transaction ID is. If the call failed with no answer, wait a minute before the check, so Permit has finished saving.

### The receipt

Payments made with `MakePayment` carry a `CaReceiptId`. `API.Pll.CaseReceipt.SearchObject` returns the receipt, including its `ReceiptFileName`, and `API.Pll.CasePayment.DownloadReceipt(fileName)` downloads that file (the wrapper sends it through the download route):

```js
const { Value: [receipt] } = await callNamed(tu.maintain.API.Pll.CaseReceipt.SearchObject, { CaReceiptId: caReceiptId })
const file = await tu.maintain.API.Pll.CasePayment.DownloadReceipt(receipt.ReceiptFileName)
```

## Void a payment

`Update` changes a payment's comment, reference or void flag. Voiding keeps the payment on record but stops it counting:

```js
await callNamed(tu.maintain.API.Pll.CasePayment.Update, {
  CaPaymentId: caPaymentId,
  Voided: 'Y',
  CommentText: 'Voided: card charge reversed by processor'
})
```

`'Y'` follows Permit's flag convention; the contract types `Voided` as a string without listing its values, so confirm it on a sandbox payment. `Update` resolves with the payment, which includes `VoidedBy` and `DateVoided` as Permit set them.

`CasePayment.Delete(caPaymentId)` removes a payment entirely. Prefer voiding, which keeps the audit trail.

## Refund a payment

A refund is recorded against a payment:

```js
await callNamed(tu.maintain.API.Pll.CasePaymentRefund.Add, {
  CaPaymentId: caPaymentId,
  RefundAmount: 50.00,
  Comments: 'Refund for cancelled reinspection'
})
```

As with payments, this records a refund your processor or finance office has already made. `CasePaymentRefund.Search` lists refunds.

## A worked example: an online "pay my permit fees" flow

1. The applicant enters their case number. Find the case (see [[Permit Workflow Tasks|Permit-Workflow-Tasks]] for an exact case-number lookup) and show `getCaseBalance(caObjectId).lines` and `totalDue`.
2. Your payment processor charges `totalDue` and returns a transaction ID.
3. Call `recordOnlinePayment(caObjectId, payer, ONLINE_TENDER_CODE, transactionId, chargedAmount)`.
4. If it rejects or the balance is not 0 afterwards, do not charge again: alert Permit staff with the case number and transaction ID, and let a person reconcile it.
5. Show the applicant their receipt.

## See also

- [[Permit Case Intake|Permit-Case-Intake]]
- [[Permit Workflow Tasks|Permit-Workflow-Tasks]]: some workflows wait for fees to be paid before the next task opens
- [[Permit Case Flags|Permit-Case-Flags]]
