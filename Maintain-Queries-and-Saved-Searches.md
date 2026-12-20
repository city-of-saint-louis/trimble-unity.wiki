Part of the [[Maintain Usage Guide|Maintain-Usage-Guide]]. Maintain has four ways to find records. Pick the first one that can express your filter:

| Way | What it is | Returns |
| --- | --- | --- |
| Helper `search(filters)` | `workorder.search`, `inspection.search`, `service_request.search`, `employee.search`, `asset.search` | IDs; load the records with `getById` |
| Saved search (`Ams/Search/*`) | A search someone built and saved in Maintain, run by its `SearchId` | Rows with the search's result fields, or IDs |
| Query language (`General/Query/*`) | Trimble Unity's query language, sent as text, with paging and a choice of returned fields | Pages of records |
| Quick search (`General/QuickSearch/QuickSearch`) | The free-text box from the Maintain toolbar | Matches across record types |

None of the saved search, query or quick search endpoints has a helper. The examples call the generated methods, and use `callNamed` from [[Calling Generated Endpoints|Maintain-Calling-Generated-Endpoints]] where an endpoint has many optional inputs.

## Helper searches

The helper searches take one filter object with the field names Maintain's `Search` endpoint uses. Most filters are **arrays**, even for one value, and the result is a list of IDs. See [[Service Requests|Maintain-Service-Requests]], [[Inspections|Maintain-Inspections]] and [[Work Orders|Maintain-Work-Orders]] for worked examples.

```js
const { Value: workOrderIds } = await tu.maintain.workorder.search({
  Status: ['OPEN'],
  EntityType: 'WATER_MAIN',
  MaxResults: 500
})
const { Value: workOrders } = await tu.maintain.workorder.getById(workOrderIds)
```

When the filter you need is not on the `Search` endpoint (a caller's phone number, a custom field, "opened more than 30 days ago and still open"), use a saved search or a query.

## Saved searches

A saved search keeps its criteria, result fields and sort order in Maintain, so staff can change what it finds without a code change. Your integration only needs its `SearchId`.

### List the saved searches

There is one list per record type. Each entry has `SearchId`, `SearchName`, `Description`, `EmployeeName` and its sharing level:

| Endpoint | Saved searches for |
| --- | --- |
| `API.Ams.Search.WorkOrderSaved()` | Work orders |
| `API.Ams.Search.RequestSaved()` | Service requests |
| `API.Ams.Search.InspectionSaved()` | Inspections |
| `API.Ams.Search.PllSaved()` | Permit (Pll) cases |
| `API.Ams.Search.GISSaved(entityTypes?)` | GIS assets, optionally only these entity types |
| `API.Ams.Search.MaterialSaved()`, `StoreTransactionSaved()`, `RequisitionSaved()`, `WorkActivitySaved()`, `WorkOrderEntitySaved()` | The other record types |
| `API.Ams.Search.SavedByType(ApplyToEntities?, DomainId?, EmployeeSid?, SearchType?)` | Any type, by number; `API.Ams.Search.Types()` lists the types |

Find a search by its name once, at start-up, and keep its `SearchId`:

```js
async function findSavedSearchId(listSaved, searchName) {
  const { Value: searches } = await listSaved()
  const matches = (searches ?? []).filter(search => search.SearchName === searchName)
  if (matches.length !== 1) {
    throw new Error(`Expected one saved search named "${searchName}", found ${matches.length}`)
  }
  return matches[0].SearchId
}

const overdueSearchId = await findSavedSearchId(
  () => tu.maintain.API.Ams.Search.WorkOrderSaved(),
  'Overdue work orders'
)
```

Names are not unique in Maintain, so the function refuses to guess. Storing the `SearchId` in configuration avoids the lookup.

### Run a saved search

`API.Ams.Search.Execute` runs the search as the integration login, with that login's security applied:

```js
// Rows with the search's own result fields
const { Value: rows } = await callNamed(tu.maintain.API.Ams.Search.Execute, {
  SearchId: overdueSearchId,
  MaxResults: 1000
})

// IDs only, for a follow-up getById
const { Value: ids } = await callNamed(tu.maintain.API.Ams.Search.Execute, {
  SearchId: overdueSearchId,
  IdsOnly: true
})

// Just the count, for a dashboard tile
const { Value: total } = await callNamed(tu.maintain.API.Ams.Search.Execute, {
  SearchId: overdueSearchId,
  TotalOnly: true
})
```

Other inputs:

| Input | Effect |
| --- | --- |
| `MaxResults` | Cap the rows. Left out or below 0, Maintain uses the domain's maximum-results preference |
| `ResultFields` | Return these fields instead of the search's result fields. Work order, service request and inspection searches only; invalid names are ignored |
| `Extent` | `{ XMin, YMin, XMax, YMax }` in the site's spatial reference: only records inside it |
| `ExcludeEmptyXY` | Only records that have coordinates |
| `IncludeSearchOrder` | Add a `SEARCHORDER` column with the search's sort position |
| `EmployeeSid` | A domain administrator can run the search as another employee |

The contract does not describe the row shape, because it depends on the search's result fields. Log one row from your search before mapping fields.

### Read or build a definition

`API.Ams.Search.Definition(SearchId)` returns the saved criteria: `SearchFields`, `SearchDateFields`, `SearchNumericFields`, `SearchCustomFields` and the result and sort fields. Use it to show staff what a search does, or to check that nobody has changed it.

`API.Ams.Search.SaveDefinition` creates a search (leave `SearchId` out) or replaces one (pass it). `SearchFor` is required and is the record type's number from `tuEnums.SearchType`:

```js
const { SearchType } = tu.maintain.tuEnums

const { Value: saved } = await callNamed(tu.maintain.API.Ams.Search.SaveDefinition, {
  SearchFor: SearchType.WorkOrder,
  SearchName: 'Integration: open water main work',
  // Copy TableName and FieldName from an existing search's Definition (see below); these are placeholders.
  SearchFields: [{ TableName: 'WORKORDER', FieldName: 'STATUS', FieldValueList: ['OPEN'] }]
})
const searchId = saved.SearchId
```

The table and field names in `SearchFields` are Maintain's database names, which the contract does not list. The reliable way to get them is to build the search in Maintain, then read it with `Definition` and copy its `SearchFields`. Delete a search with `API.Ams.Search.DeleteDefinitions([searchId])`.

## The query language

`General/Query` runs Trimble Unity's query language. A query names a query type and a condition, such as `Employee(EmployeeSid = 1234)`, and returns pages of records with only the fields you ask for.

### Learn what you can query

```js
// Every query type, such as 'Employee'
const { Value: queryTypes } = await tu.maintain.API.General.Query.QueryTypes()

// The searchable and returnable fields of one type
const { Value: schema } = await callNamed(tu.maintain.API.General.Query.QuerySchema, {
  QueryType: 'Employee',
  IncludeSchemaDataOptions: true
})
// schema.Search.SearchFields: what you can filter on
// schema.Response.ResponseFields: what you can return
```

`QuerySchema` is the source of truth for field names: they are not always the same as the record's field names elsewhere in the API.

### Validate, then run

```js
const queryValue = `Employee(EmployeeSid = ${employeeSid})`

await callNamed(tu.maintain.API.General.Query.ValidateQuery, { Query: queryValue })

const { Value: page } = await callNamed(tu.maintain.API.General.Query.Query, {
  QueryValue: queryValue,
  PageSize: 100
})
// page: { Results: [...], HasMore, Page, TotalRecordCount }
```

The `Employee(EmployeeSid = …)` form is the one the live contract tests run against the City's sandbox. Build other conditions from the field names `QuerySchema` gives you, and run `ValidateQuery` while you develop: it reports a syntax error without running anything.

`Query` also takes:

| Input | Effect |
| --- | --- |
| `Page`, `PageSize` | Paging. `PageSize` is at most 1000 |
| `RecordCountOnly` | Return only `TotalRecordCount` |
| `SortField`, `SortDescending` | Sort order |
| `ResponseFields` | Which fields to return, as a `DynamicResponseDefinition`; check it with `ValidateResponseDefinition` |
| `Variables` | Values for variables in the query text, as a `DynamicVariableMap` |
| `BoundaryId` or `BoundaryJson`, `InsideBoundary`, `ClipType` | Limit to a saved boundary or a polygon (in the site's spatial reference; it is not reprojected) |

### Read every page

```js
async function runQueryAllPages(queryValue, pageSize = 500) {
  const results = []
  for (let page = 1; ; page++) {
    const { Value } = await callNamed(tu.maintain.API.General.Query.Query, {
      QueryValue: queryValue,
      Page: page,
      PageSize: pageSize
    })
    results.push(...(Value?.Results ?? []))
    if (!Value?.HasMore) {
      return results
    }
  }
}
```

Check `TotalRecordCount` with `RecordCountOnly: true` first if the result could be large.

### Saved queries

Queries can be saved in Maintain the same way searches are:

```js
// Queries the integration login created or can see
const { Value: savedQueries } = await callNamed(tu.maintain.API.General.Query.SavedQueries, {
  QueryType: 'Employee'
})
// [{ Id, Name, QueryType, Query, ... }]

// Run one, optionally narrowing it with extra query text of the same type
const { Value: page } = await callNamed(tu.maintain.API.General.Query.RunById, {
  QueryId: savedQueries[0].Id,
  PageSize: 100
})
```

`API.General.Query.SearchToQuery(searchIds)` converts saved searches to queries, which is useful when moving an integration from saved searches to the query language.

## Quick search

The same free-text search staff use from the toolbar:

```js
const { Value: matches } = await tu.maintain.API.General.QuickSearch.QuickSearch('1200 MARKET', 25)
```

It is handy for a "find anything" box. For an integration, prefer a filter that cannot match the wrong record type.

## Choosing between them

- **One record type, a filter the helper supports:** helper `search`.
- **Staff own the criteria, or the filter is complicated:** a saved search, so the criteria can change without a release.
- **You need paging, chosen fields or a boundary:** the query language.
- **Several unrelated lookups at once:** run them together with [[Batch Execute|Maintain-Batch-Execute]].

## See also

- [[Calling Generated Endpoints|Maintain-Calling-Generated-Endpoints]] for `callNamed`
- [[Work Orders|Maintain-Work-Orders]], [[Service Requests|Maintain-Service-Requests]], [[Inspections|Maintain-Inspections]]
