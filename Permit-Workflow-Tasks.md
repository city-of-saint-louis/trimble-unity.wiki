Part of the [[Maintain Usage Guide|Maintain-Usage-Guide]]. When Trimble Unity Permit creates a case, it copies the template's workflow onto the case as **case tasks**: reviews, inspections, approvals and so on. This page reads a case's tasks, finds the ones waiting for someone, gives a task its result, assigns and schedules tasks, and comments on them.

> **Tested live on 2026-12-19, partly.** On the City's sandbox (release 1.3.0, a disposable `TU-TEST` case, deleted afterwards), `CaseTask.ByCaObjectId`, `CaseTask.Search`, `CaseTask.ByIds` and `CaseTaskResults.ByCaTaskIds` worked. The sandbox template has no workflow tasks, so a new case has none, and the API cannot create task definitions: `CaseTask.Add` with a made-up `TaskId`, and `SetResult` and `Update` on a task that does not exist, gave HTTP 500, and `CaseTaskComments.Add` was refused with `CaTaskIdIsInvalid`. The result, assignment, scheduling and comment examples below follow the contract but have not yet changed a real task. Add tasks to a sandbox template in Permit's admin site and try them before relying on them. None of these endpoints has a helper module; the examples use the generated methods and `callNamed` from [[Calling Generated Endpoints|Maintain-Calling-Generated-Endpoints]].

## How a task is identified

| ID | What it is |
| --- | --- |
| `CaObjectId` | The case. `permit.submitCase` returns it; [[Permit Case Intake|Permit-Case-Intake]] shows how to find it by case number or person |
| `CaTaskId` | One task on one case. Use this for everything on this page |
| `TaskId`, `TaskCode`, `TaskDesc` | The task's definition in the template, the same on every case. Match on `TaskCode` in your code, never on a `CaTaskId` |

Several fields are Permit's `'Y'`/`'N'` flags, as strings:

| Field | `'Y'` means |
| --- | --- |
| `TaskAvailableFlag` | The workflow has reached the task: it is waiting for someone |
| `TaskCompleteFlag` | The task has a result |
| `ExpiredFlag` | The task has expired |

People fields (`ResponsibleUserId`, `TaskCompletedBy`) hold a Maintain employee SID. For the integration login, `tu.maintain.employee.current()` resolves with `Value.EmployeeSid`. Check on your site that a task staff completed shows their `EmployeeSid` in `TaskCompletedBy` before relying on this.

## Read a case's tasks

```js
async function getCaseTasks(caObjectId) {
  const { Value: tasks } = await tu.maintain.API.Pll.CaseTask.ByCaObjectId(caObjectId)
  return tasks ?? []
}
```

Each task has `CaTaskId`, `TaskCode`, `TaskDesc`, `TaskType`, the flags above, `ResultCode` once it has one, `ResponsibleUserId`, `ResponsibleDeptId`, `ResponsibleDivId`, the dates (`TaskAvailableDate`, `TargetStartDate`, `TargetEndDate`, `ActualStartDate`, `ActualEndDate`, `TaskCompleteDate`) and its place in the workflow (`StartPoint`, `EndPoint`).

### The tasks that are waiting

```js
const isOpen = task => task.TaskAvailableFlag === 'Y' && task.TaskCompleteFlag !== 'Y'

async function getOpenTasks(caObjectId) {
  return (await getCaseTasks(caObjectId)).filter(isOpen)
}
```

### A case's progress, for a status page

```js
async function getCaseProgress(caObjectId) {
  const tasks = await getCaseTasks(caObjectId)
  return tasks.map(task => ({
    task: task.TaskDesc,
    state: task.TaskCompleteFlag === 'Y' ? `Done: ${task.ResultCode}`
      : task.TaskAvailableFlag === 'Y' ? 'In progress'
      : 'Not started',
    due: task.TargetEndDate ?? null
  }))
}
```

Pass `CheckRelatedItems: true` (the second input) to have Permit also check each task's related items.

## Find tasks waiting for a person

`Pll/CaseTask/Search` filters across every case and returns `CaTaskId`s. Load the tasks with `ByIds`:

```js
async function getInbox(employeeSid) {
  const { Value: caTaskIds } = await callNamed(tu.maintain.API.Pll.CaseTask.Search, {
    ResponsibleUserId: employeeSid,
    TaskAvailable: true,
    TaskComplete: false
  })
  if (!caTaskIds?.length) {
    return []
  }
  const { Value: tasks } = await tu.maintain.API.Pll.CaseTask.ByIds(caTaskIds)
  return tasks
}
```

`TaskType` narrows it to one kind of task. On the sandbox `ByIds([])` resolved with nothing, but the live contract test saw `CaTaskIdIsNull` for a missing list, so the check skips the call.

## Give a task its result

A task is completed by giving it one of its result codes. The result decides what the workflow does next: open the next task, close the case, insert a re-inspection and so on, as the template's result set says.

### See which results a task can take

```js
async function getTaskResults(caTaskId) {
  const { Value: results } = await tu.maintain.API.Pll.CaseTaskResults.ByCaTaskIds([caTaskId])
  return (results ?? []).map(result => ({
    code: result.ResultCode,
    description: result.ResultDesc,
    label: result.ResultDisplay,
    closesTask: result.CloseTaskFlag === 'Y',
    opensNextTask: result.NextTaskFlag === 'Y',
    setsCaseStatus: result.CaseStatus ?? null
  }))
}
```

These rows are the task's own copy of the result set its template task uses. Each result also carries `SkipTaskFlag`, `InsertFlag`, `ReInsertFlag` and `ExtendExpirationDateFlag`, which say what else choosing it does. `CaseTaskResults.SearchObject` filters result rows by any of these fields when you need to search across tasks.

### Set the result

```js
async function completeTask(caTaskId, resultCode, completedBySid) {
  const allowed = await getTaskResults(caTaskId)
  if (!allowed.some(result => result.code === resultCode)) {
    throw new Error(`Task ${caTaskId} has no result ${resultCode}; it allows ${allowed.map(result => result.code).join(', ')}`)
  }
  const { Value: task } = await callNamed(tu.maintain.API.Pll.CaseTask.SetResult, {
    CaTaskId: caTaskId,
    ResultCode: resultCode,
    TaskCompleteDate: new Date().toISOString(),
    TaskCompletedBy: completedBySid
  })
  return task
}
```

`SetResult` resolves with the updated task. Read the case's tasks again afterwards to see what the result opened: the next task's `TaskAvailableFlag` becomes `'Y'`.

Checking the code first, as above, gives a clear message that lists the allowed codes. On the sandbox, `SetResult` for a task that does not exist answered with a bare HTTP 500 (`TUError` code 6), which says nothing about the cause.

### Complete a task by its code

Integrations usually know the task by its template code (for example, a "Zoning review" task that an outside system approves):

```js
async function completeTaskByCode(caObjectId, taskCode, resultCode, completedBySid) {
  const openTasks = await getOpenTasks(caObjectId)
  const matches = openTasks.filter(task => task.TaskCode === taskCode)
  if (matches.length !== 1) {
    throw new Error(`Expected one open ${taskCode} task on case ${caObjectId}, found ${matches.length}`)
  }
  return completeTask(matches[0].CaTaskId, resultCode, completedBySid)
}
```

A template can use the same task twice (a re-inspection, for instance), so refuse to guess when more than one is open.

## Assign a task

`Pll/CaseTask/Update` changes a task's fields. Every input is optional, so send only what changes, with `CaTaskId`:

```js
await callNamed(tu.maintain.API.Pll.CaseTask.Update, {
  CaTaskId: caTaskId,
  ResponsibleUserId: reviewerSid
})

// Assign to a department or division instead of a person
await callNamed(tu.maintain.API.Pll.CaseTask.Update, {
  CaTaskId: caTaskId,
  ResponsibleDeptId: departmentId,
  ResponsibleDivId: divisionId
})

// Move the target dates
await callNamed(tu.maintain.API.Pll.CaseTask.Update, {
  CaTaskId: caTaskId,
  TargetStartDate: '2027-01-04T09:00:00',
  TargetEndDate: '2027-01-08T17:00:00'
})
```

The published API has no list of Permit departments or divisions (only `Department.Add` and `Division.Add`), so copy the IDs from tasks staff have already assigned, or from Permit's admin site.

Use `SetResult`, not `Update`, to complete a task. `Update` can write `ResultCode` and `TaskCompleteFlag` directly, but that skips what the result is configured to do next.

## Schedule an inspection

Inspection tasks have their own scheduling call, which sets the inspector and the date in one step:

```js
// Optional: the times Permit offers for this task, starting from a date
const { Value: slots } = await callNamed(tu.maintain.API.Pll.CaseTask.AvailableInspectionTimes, {
  CaTaskId: caTaskId,
  RequestedDate: '2027-01-05',
  SearchDays: 5
})

const { Value: scheduled } = await callNamed(tu.maintain.API.Pll.CaseTask.ScheduleInspection, {
  CaTaskId: caTaskId,
  ResponsibleUserId: inspectorSid,
  TargetStartDate: '2027-01-05T10:00:00'
})
```

`ConcurrentCaTaskIds` schedules other inspection tasks on the case for the same visit. To cancel, call `API.Pll.CaseTask.CancelInspection(caTaskId, sendNotification)`; the second input says whether to notify the public-access user.

## Comment on a task

Task comments are separate from case comments:

```js
await tu.maintain.API.Pll.CaseTaskComments.Add(caTaskId, 'Plans reviewed; setback on the north side is 4 ft short.')

const { Value: comments } = await tu.maintain.API.Pll.CaseTaskComments.ByCaTaskId(caTaskId)
// [{ CommentId, Comments, AuthorName, DateCreated, IsPublic, ... }]
```

Pass `ParentCommentId` (the fourth input) to reply to a comment. For comments on the case itself, with the assignee notified, use `tu.maintain.comment.add({ recordType: 'Case', ... })`.

Corrections requested during a review are their own records: `API.Pll.CaseCorrections.ByCaTaskIds([caTaskId])` lists them, and `CaseCorrections.Add` and `Update` manage them.

## Add or remove a task

Usually the template's workflow adds tasks. To add one by hand:

```js
await callNamed(tu.maintain.API.Pll.CaseTask.Add, {
  CaObjectId: caObjectId,
  TaskId: taskDefinitionId,  // the template task's TaskId
  StartPoint: startPoint,
  EndPoint: endPoint
})
```

`StartPoint` and `EndPoint` place the task in the workflow; copy them from the neighbouring tasks in `ByCaObjectId` and set `InsertBeforeStartPoint` when inserting. `API.Pll.CaseTask.Delete(caTaskId)` removes one task. Prefer leaving workflow changes to staff in Permit: a wrongly placed task can stall a case.

## A worked example: an outside review approves a task

An outside agency's system calls your service with a case number and its decision. Find the case, check the zoning review is open, and record the result:

```js
const ZONING_TASK = 'ZONEREV'   // your template's task code
const RESULTS = { approved: 'APPROVED', denied: 'DENIED' } // your result codes

async function recordZoningDecision(caseNumber, decision, note) {
  const { Value: caObjectIds } = await callNamed(tu.maintain.API.Pll.CaseObject.Search, { CaseNumber: caseNumber })
  if (!caObjectIds?.length) {
    throw new Error(`No case ${caseNumber}`)
  }
  const { Value: cases } = await tu.maintain.API.Pll.CaseObject.ByIds(caObjectIds)
  const matches = (cases ?? []).filter(c => c.CaseNumber?.trim().toUpperCase() === caseNumber.trim().toUpperCase())
  if (matches.length !== 1) {
    throw new Error(`Expected one case ${caseNumber}, found ${matches.length}`)
  }

  const { Value: me } = await tu.maintain.employee.current()
  const task = await completeTaskByCode(matches[0].CaObjectId, ZONING_TASK, RESULTS[decision], me.EmployeeSid)
  if (note) {
    await tu.maintain.API.Pll.CaseTaskComments.Add(task.CaTaskId, note)
  }
  return task
}
```

The task code and result codes are examples: read yours from a case's tasks and `getTaskResults`. `CaseObject.Search` matches part of a case number, which is why the function keeps only the exact match.

## See also

- [[Permit Case Intake|Permit-Case-Intake]] to create a case
- [[Permit Case Flags|Permit-Case-Flags]] and [[Permit Fees and Payments|Permit-Fees-and-Payments]]
- [[Queries and Saved Searches|Maintain-Queries-and-Saved-Searches]]: `Ams/Search/PllSaved` lists Permit saved searches, which can find tasks by criteria `CaseTask/Search` lacks
