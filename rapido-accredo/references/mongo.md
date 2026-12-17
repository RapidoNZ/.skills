# Mongo data

Some companies keep data outside Accredo in their own Mongo database, for example a web shop's vehicle fitment tables and its search log. Rapido can give read-only access to chosen collections of it. Nothing is reachable until Rapido sets up the collections and fields for your company, and the tools below only appear once it has.

> Signed in through the connector, the `docs` tool shows here the collections and fields you can read, if Rapido has set any up for your company.

## The tools

- `mongo_describe` with no `collection` lists the collections you can read, what each holds and its readable fields. Call it first. With a `collection` it returns that collection's schema: every readable field path (nested and array fields as dotted paths, like `Vehicles.VehicleType`), its types, how often it is present in up to 200 of the newest documents, and the estimated number of documents.
- `mongo_sample` returns 1 to 5 real documents (default 3, newest first), cut to the readable fields, with long strings and arrays shortened. Use it to see what the data looks like.
- `mongo_find` returns documents: a filter, the fields to return (`projection`), `sort`, `limit` (up to 500, default 50) and `skip`.
- `mongo_aggregate` runs an aggregation pipeline (up to 30 stages, 500 rows, default 100). Count with `[{"$match": ...}, {"$count": "n"}]`, and break counts down with `$group`.

Everything is read-only. The tools never take a database name: `collection` picks one of your own allowlisted collections, and anything else is refused.

## What you can see

- **Only allowlisted fields.** Each collection has a field list. Every query starts from documents already cut to those fields, so a filter, sort or group on any other field sees nothing, and every row is cut back to them (plus the names your own stages compute) before it is returned. `meta.notes` says when values were left out.
- **Fixed filters.** Some collections only show a subset of their rows. `mongo_describe` marks them `filtered`, and its estimated count is left out for them.
- **No people.** Fields that identify a person or device (user ids, emails, IPs) and Mongo ids that are not plain values fail the call with `result_withheld`. Group or project them away. `mongo_describe` and `mongo_sample` leave such fields out instead, and `mongo_sample` shows a Mongo id only as its type, like `(ObjectId)`.
- **No credentials.** Collections and fields that look like tokens, passwords, secrets or keys are never readable.

## Filters

A filter is a Mongo query on the allowlisted fields: `{"VehicleMake": "TOYOTA", "VehicleYear": {"$gte": 2015}}`. Use dotted paths for nested fields: `{"Vehicles.VehicleType": "SR5"}`. Write dates as `{"$date": "2026-09-01"}`.

Filters allow only these operators: `$eq`, `$ne`, `$gt`, `$gte`, `$lt`, `$lte`, `$in`, `$nin`, `$exists`, `$regex`, `$options`, `$and`, `$or`, `$nor`, `$not`, `$elemMatch`, `$size`, `$all`, `$type` and `$expr` (with the expression operators below). Any other operator is refused with `bad_input`, and so is a path below a field of the list.

## Pipelines

`mongo_aggregate` allows these stages: `$match`, `$project`, `$group`, `$sort`, `$limit`, `$skip`, `$unwind`, `$count`, `$addFields`, `$set` and `$lookup`.

- `$lookup` may only join another of your allowlisted collections, on a field of that collection's list (`foreignField`). The joined documents are cut to that collection's fields too.
- Expressions allow only these operators:
  - values: `$literal`;
  - arithmetic: `$add`, `$multiply`, `$subtract`, `$divide`, `$mod`, `$abs`, `$floor`, `$ceil`, `$round`, `$trunc`;
  - comparison: `$eq`, `$ne`, `$gt`, `$gte`, `$lt`, `$lte`, `$cmp`;
  - logic: `$and`, `$or`, `$not`, `$cond`, `$ifNull`, `$switch`;
  - text: `$concat`, `$substrCP`, `$toLower`, `$toUpper`, `$trim`, `$split`, `$strLenCP`, `$indexOfCP`, `$regexMatch`;
  - dates: `$dateToString`, `$year`, `$month`, `$dayOfMonth`, `$dateTrunc`;
  - conversion: `$toDate`, `$toString`, `$toInt`, `$toDouble`, `$toDecimal`;
  - arrays: `$size`, `$in`, `$arrayElemAt`, `$first`, `$last`, `$filter`, `$map`.
- `$group` allows these accumulators: `$sum`, `$avg`, `$min`, `$max`, `$count`, `$first`, `$last`, `$push` and `$addToSet`.
- Variables: `$$NOW`, `$$REMOVE`, `$$this` or the `as` name inside `$map` and `$filter`, and the names a `$lookup` declares in `let`.
- A conversion takes a field of the list or a plain value, not another expression. Wrap it in `$ifNull` for empty fields: `{"$ifNull": [{"$toString": "$parameters.width"}, ""]}`.
- `$map` and `$filter` take an array field of the list as `input` and cannot be nested.
- A list of values (in `$in`, `$nin`, `$or`, `$literal` and the like) holds at most 100 items. A filter, sort, projection or pipeline is at most 16 KB.
- A field of the list that holds a sub-document reads as `null`; an array field keeps only its plain values.
- Every other stage, operator, accumulator and variable (`$out`, `$merge`, `$function`, `$where`, `$getField`, `$objectToArray`, `$$ROOT` and so on) is refused with `bad_input`, anywhere in the pipeline, including inside a `$lookup`.
- A query runs for at most 30 seconds and returns at most 500 rows and 256 KB. A single row over 256 KB is never returned; the answer is marked as cut. Two queries run at a time per company.

## Refusals

| Code | Meaning |
| --- | --- |
| `bad_input` | The filter or pipeline uses a stage, operator, collection or field that is not allowed. The message names it. |
| `result_withheld` | A row held a person's id, an email or IP, or a raw Mongo id. Project or group it away. |
| `source_timeout` | The query ran past 30 seconds (10 for `mongo_describe` and `mongo_sample`). Narrow the filter or add a `$match` first. |
| `source_busy` | Two Mongo queries are already running for your company. Wait a moment. |
| `not_available` | Mongo data is not set up for your company. |

## Examples: BGM vehicles and fitment

These use BGM's collections: `BGM_Vehicle` (one document per vehicle, with its lines in `Vehicles`), `BGM_Fitment` (which product fits which vehicle line), `BGM_VehicleAccessory` (nuts, rings and bolts per vehicle and wheel) and `functionAnalytics` (the shop's fitment search log).

### Vehicles for a make and year

`mongo_find` with:

```json
{"collection": "BGM_Vehicle", "filter": {"VehicleMake": "TOYOTA", "VehicleModel": "HILUX", "VehicleYear": {"$gte": 2016}}, "projection": ["VehicleID", "VehicleMake", "VehicleModel", "VehicleYear", "PCD", "CentreBore"], "sort": {"VehicleYear": -1}}
```

### How many products fit each vehicle type

`mongo_aggregate` on `BGM_Fitment` with:

```json
[{"$match": {"VehicleMake": "TOYOTA", "Excluded": {"$ne": true}}}, {"$group": {"_id": "$VehicleType", "products": {"$sum": 1}}}, {"$sort": {"products": -1}}, {"$limit": 20}]
```

### Fitments with the vehicle's wheel specs

`mongo_aggregate` on `BGM_Fitment` with:

```json
[{"$match": {"ProductCode": "ABC123"}}, {"$lookup": {"from": "BGM_Vehicle", "localField": "VehicleID", "foreignField": "VehicleID", "as": "vehicle"}}, {"$unwind": "$vehicle"}, {"$project": {"VehicleMake": 1, "VehicleModel": 1, "VehicleYear": 1, "PCD": "$vehicle.PCD", "CentreBore": "$vehicle.CentreBore"}}]
```

### Fitment searches by month

The shop's search log, counted per month: tyre size searches labelled by size, vehicle searches labelled by make, model and year, and how many found nothing. `mongo_aggregate` on `functionAnalytics` with:

```json
[{"$match": {"timestamp": {"$gte": {"$date": "2026-09-01"}, "$lt": {"$date": "2026-10-01"}}, "functionName": {"$in": ["bgm_getTyreFitment", "bgm_getFitmentsMMY", "bgm_getFitmentsMMYUpSell", "bgm_getPageFitmentsMMY"]}, "$nor": [{"functionName": "bgm_getTyreFitment", "parameters.width": null, "parameters.profile": null, "parameters.diameter": null, "parameters.searchTerm": {"$in": ["", null]}}]}}, {"$set": {"month": {"$dateToString": {"date": "$timestamp", "format": "%Y-%m"}}, "kind": {"$cond": [{"$eq": ["$functionName", "bgm_getTyreFitment"]}, "tyre", "vehicle"]}, "label": {"$cond": [{"$eq": ["$functionName", "bgm_getTyreFitment"]}, {"$concat": [{"$ifNull": [{"$toString": "$parameters.width"}, ""]}, "/", {"$ifNull": [{"$toString": "$parameters.profile"}, ""]}, "R", {"$ifNull": [{"$toString": "$parameters.diameter"}, ""]}]}, {"$trim": {"input": {"$concat": [{"$ifNull": [{"$toString": "$vehicle.make"}, ""]}, " ", {"$ifNull": [{"$toString": "$vehicle.model"}, ""]}, " ", {"$ifNull": [{"$toString": "$vehicle.year"}, ""]}]}}}]}}}, {"$group": {"_id": {"month": "$month", "kind": "$kind", "label": "$label"}, "searches": {"$sum": 1}, "zeroResults": {"$sum": {"$cond": [{"$eq": ["$resultCount", 0]}, 1, 0]}}}}, {"$project": {"_id": 0, "month": "$_id.month", "kind": "$_id.kind", "label": "$_id.label", "searches": 1, "zeroResults": 1}}, {"$sort": {"month": 1, "searches": -1, "label": 1}}]
```

- The `$nor` drops the call `bgm_getTyreFitment` logs with every size empty; it is not a search.
- Only tyre searches: `"functionName": "bgm_getTyreFitment"` in the first `$match`. Only vehicle searches: the other three names.
- One size: add `"parameters.width": {"$in": [265, "265"]}` (and `profile`, `diameter`) to the first `$match`; the shop logs sizes as numbers or text.
- One vehicle or size text: add `{"$match": {"label": {"$regex": "hilux", "$options": "i"}}}` after the `$set`.
- Total searches: replace the last two stages with `{"$group": {"_id": null, "searches": {"$sum": "$searches"}}}`.

### Vehicle searches that found nothing

`mongo_aggregate` on `functionAnalytics` with:

```json
[{"$match": {"functionName": "bgm_getFitmentsMMY", "resultCount": 0}}, {"$group": {"_id": {"make": "$vehicle.make", "model": "$vehicle.model", "year": "$vehicle.year"}, "searches": {"$sum": 1}}}, {"$sort": {"searches": -1}}, {"$limit": 20}]
```

The shop logs tyre size searches (`bgm_getTyreFitment`) and vehicle make/model/year searches (`bgm_getFitmentsMMY`, `bgm_getFitmentsMMYUpSell`, `bgm_getPageFitmentsMMY`). Wheel size searches are not logged.
