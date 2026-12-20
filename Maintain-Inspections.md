Part of the [[Maintain Usage Guide|Maintain-Usage-Guide]].

`inspection.search` filters directly on a linked service request (`RequestId`) and on assets (`EntityType` + `EntityUids`). Both return inspection IDs; load the records with `inspection.getById`.

## By linked service request

```js
async function getInspectionsForRequests(requestIds) {
  const { Value: inspectionIds } = await tu.maintain.inspection.search({ RequestId: requestIds })
  if (!inspectionIds?.length) {
    return []
  }
  const { Value: inspections } = await tu.maintain.inspection.getById(inspectionIds)
  return inspections
}

await getInspectionsForRequests([5001])
```

The `RequestId` filter is an array of request IDs, so one search covers several requests. An inspection record itself has no `RequestId` field, so this search is the way to go from a request to its inspections.

## By asset ID

An asset is identified by its entity type (the GIS layer, such as `WATER_MAIN`) and its `EntityUid`. List the types with `tu.maintain.asset.getEntityTypes()`.

```js
async function getInspectionsForAsset(entityType, entityUid) {
  const { Value: inspectionIds } = await tu.maintain.inspection.search({
    EntityType: entityType,
    EntityUids: [entityUid]
  })
  if (!inspectionIds?.length) {
    return []
  }
  const { Value: inspections } = await tu.maintain.inspection.getById(inspectionIds)
  return inspections
}
```

`EntityType` is a single string; `EntityUids` takes several UIDs of that type. Add `Status` (an array), `InspDateBegin`/`InspDateEnd` or `MaxResults` to narrow the result.

For a quick history instead of full records, `tu.maintain.asset.getInspections(entityType, entityUid)` returns one summary row per inspection: `Id`, `Sid`, `Kind`, `Description`, `Status` and its dates.

## Related helpers

- `inspection.getResults(inspectionId)`: the inspection's answers
- `inspection.getComments(inspectionId)`
- Inspections on a work order have no helper: use `tu.maintain.API.Ams.Inspection.ByWorkOrderIds(['WO-100'])`

## See also

- [[Service Requests|Maintain-Service-Requests]]
- [[Work Orders|Maintain-Work-Orders]]
- [[Queries and Saved Searches|Maintain-Queries-and-Saved-Searches]]
