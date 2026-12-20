Part of the [[Maintain Usage Guide|Maintain-Usage-Guide]].

This page is for the developer who runs the integration. `submitCase` saves every submission to `cacheDir` before it sends anything, and keeps a status for it there. Three helpers work on that cache:

- `permit.resubmit` continues one submission that did not finish.
- `permit.resubmitFailed` does that for every unfinished submission, oldest first.
- `permit.rotateSubmissions` deletes old submissions so the cache does not grow for ever.

None of them needs the original submission again: everything, including the documents, is read from the cache.

## What is in the cache

```
<cacheDir>/
  2026-12/              month, in UTC
    18/                 day, in UTC
      <submissionId>/
        submission.json     the submission, without document bytes
        files/0-site-plan.pdf
        status.json         status, timestamps, attempts, caObjectId, per-document results, issues
        lock                present while a call is working on the submission
```

The cache holds residents' names, addresses and documents in plain files. Put it in a folder only the service account can read, on a local disk (the lock is not reliable on network shares), and rotate it.

Two statuses appear only in the cache: `pending` (saved, not yet sent) and `sending` (written just before the create call). A `pending` or `sending` submission with no fresh lock means the call that owned it crashed, so the helpers below treat it as `failed` or `unknown`.

To see what is there:

```js
const unfinished = await tu.maintain.permit.listSubmissions({
  cacheDir: CACHE_DIR,
  status: ['failed', 'unknown', 'partial', 'needsReview'] // optional: one status or a list
})
// newest first: [{ submissionId, status, createdAt, updatedAt, caObjectId, caseNumber, attempts, folder }]

const details = await tu.maintain.permit.getSubmission({ cacheDir: CACHE_DIR, submissionId: 'APP-2027-0001' })
// status.json plus `submission`, or null when no submission has that ID
```

`listSubmissions` also takes `from` and `to` dates (UTC), and lists a folder whose `status.json` cannot be read as `unreadable` instead of throwing. `getSubmission` rejects when `status.json` is missing or unreadable.

## `resubmit`: retry one submission

```js
const result = await tu.maintain.permit.resubmit({ cacheDir: CACHE_DIR, submissionId: 'APP-2027-0001' })
```

It resolves with the same result shape as `submitCase`. It also takes `createTimeoutMs` and `signal`, with the same rules. What it does depends on the stored status:

| Stored status | What `resubmit` does |
| --- | --- |
| `pending` or `failed`, never sent | Runs again from loading the template rules, so a fixed template or a corrected permission takes effect |
| Sent before with no `caObjectId` (`unknown`, `sending`, or `failed`/`pending` after an earlier send) | Checks whether the earlier attempt made the case before sending again (see below) |
| `partial` | The case exists, so it redoes only the uploads and labels that failed, then reads the case back. An upload that actually landed is adopted, not sent twice |
| `complete`, `invalid` or `needsReview` | Rejects with `NOT_RESUBMITTABLE: <status>` |

When the case might already exist, `resubmit` makes sure it never creates a second one:

1. **Quiet period.** For 15 minutes after an `unknown` or `sending` attempt started, Permit may still be saving the first case, so `resubmit` sends nothing. The result stays `unknown` with `DUPLICATE_CHECK_TOO_SOON`, and its message says when to try again.
2. **Duplicate check.** It searches cases by `CaseName`, reads the matches, and looks for one with the same name (ignoring case and surrounding spaces), the same `BusCaseId`, created no earlier than 5 minutes before the attempt started.
3. **Act on the result.**
   - Exactly one match: the case is adopted, and documents and read-back carry on from there.
   - No match: the create call is sent again.
   - Several matches, or a match it cannot be sure of: `needsReview` with `DUPLICATE_AMBIGUOUS`. A person must decide.
   - The search itself failed: nothing is sent, and the status stays `unknown` with `DUPLICATE_CHECK_FAILED`, so a later retry tries again.

`resubmit` rejects, rather than resolving, in these cases:

| Rejection | Cause | What to do |
| --- | --- | --- |
| `TUError`, `Message` starts with `NOT_RESUBMITTABLE` (`Code` 202) | The status is `complete`, `invalid` or `needsReview` | `invalid`: call `submitCase` with corrected data and a new ID. `needsReview`: a person checks the case |
| `TUError`, `Message` starts with `SUBMISSION_LOCKED` (`Code` 201) | Another call is working on this submission | Try again later |
| `Error`: no cached submission has the ID | Wrong ID or `cacheDir` | Check both |
| `TypeError` | Bad arguments, such as a relative `cacheDir` | Fix the call |

Use `resubmit` yourself after fixing something by hand. For example, once the integration's role has been given "Related Documents - Edit", resubmit each `partial` submission that was held back with `LABEL_NOT_PERMITTED`:

```js
const held = await tu.maintain.permit.listSubmissions({ cacheDir: CACHE_DIR, status: 'partial' })
for (const { submissionId } of held) {
  const result = await tu.maintain.permit.resubmit({ cacheDir: CACHE_DIR, submissionId })
  logger.info('resubmitted permit submission', { submissionId, status: result.status })
}
```

## `resubmitFailed`: retry everything that can be retried

```js
const outcomes = await tu.maintain.permit.resubmitFailed({
  cacheDir: CACHE_DIR,
  statuses: ['failed', 'unknown', 'partial'], // optional: this is the default
  limit: 20                                   // optional: at most 20 retries in this run
})
// [{ submissionId, result?, skipped?, error? }, ...]
```

It runs `resubmit` on one submission at a time, oldest first. Each outcome has exactly one of:

- `result`: what `resubmit` resolved with.
- `skipped`: either `SUBMISSION_LOCKED` (another call has it), or a `LABEL_NOT_PERMITTED` message for a `partial` submission whose only problem is the missing label permission. Retrying cannot fix a permission, so fix the role and call `resubmit` yourself.
- `error`: the message of anything `resubmit` threw. One submission's error does not stop the loop.

`limit` counts only submissions actually retried; skipped ones do not use it up.

Run `resubmitFailed` from one scheduled job, never from several at once. The lock stops two calls from working on the same submission, but overlapping runs still compete and skip each other's work.

## `rotateSubmissions`: delete old submissions

```js
const { removed, kept } = await tu.maintain.permit.rotateSubmissions({
  cacheDir: CACHE_DIR,
  olderThanDays: 30,
  includeUnfinished: false // optional: the default
})
```

It deletes submissions created more than `olderThanDays` days ago, then removes empty day and month folders, and resolves with the IDs it removed and kept. `olderThanDays` must be a whole number of 0 or more, or it throws a `TypeError`.

- By default it removes only `complete` and `invalid` submissions. Every other status still holds the only copy of data that has not reached Permit, so it is kept. Pass `includeUnfinished: true` to remove those too, once you are sure they are no longer needed.
- A folder whose `status.json` cannot be read is dated from its folder and counts as unfinished.
- A folder with a fresh lock is never removed.

Rotation does not take the lock, so run it when no retry job is running.

## A scheduled job

One job that retries, reports what needs a person, and rotates, run on a single schedule (for example every 30 minutes):

```js
const RETRY_LIMIT = 20
const KEEP_DAYS = 30

async function runPermitSubmissionJob() {
  const outcomes = await tu.maintain.permit.resubmitFailed({ cacheDir: CACHE_DIR, limit: RETRY_LIMIT })
  for (const { submissionId, result, skipped, error } of outcomes) {
    if (error) {
      logger.error('permit resubmit failed', { submissionId, error })
    } else if (skipped) {
      logger.warn('permit resubmit skipped', { submissionId, skipped })
    } else {
      logger.info('permit resubmitted', { submissionId, status: result.status, caseNumber: result.caseNumber })
    }
  }

  const needsReview = await tu.maintain.permit.listSubmissions({ cacheDir: CACHE_DIR, status: 'needsReview' })
  if (needsReview.length > 0) {
    notifyPermitStaff(needsReview.map(({ submissionId, caseNumber }) => ({ submissionId, caseNumber })))
  }

  const { removed } = await tu.maintain.permit.rotateSubmissions({ cacheDir: CACHE_DIR, olderThanDays: KEEP_DAYS })
  logger.info('permit cache rotated', { removedCount: removed.length })
}
```

A submission that stays `unknown` with `DUPLICATE_CHECK_TOO_SOON` is simply picked up again by a later run once its quiet period ends.

## Retry issue codes

| Code | Status it leaves | Meaning |
| --- | --- | --- |
| `DUPLICATE_CHECK_TOO_SOON` | `unknown` | Within 15 minutes of the last attempt; nothing was sent |
| `DUPLICATE_CHECK_FAILED` | `unknown` | The duplicate check could not run; nothing was sent. Retried later |
| `DUPLICATE_AMBIGUOUS` | `needsReview` | It could not tell whether an earlier attempt made the case, or which file an uploaded document is |
| `LABEL_NOT_PERMITTED` | `partial` | The login's role lacks "Related Documents - Edit"; `resubmitFailed` skips these |
| `SUBMISSION_LOCKED` | unchanged | Another call holds the submission's lock |
| `NOT_RESUBMITTABLE` | unchanged | The status is `complete`, `invalid` or `needsReview` |

## See also

- [[Permit Case Intake|Permit-Case-Intake]]
