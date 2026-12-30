# ![Logo](docs/leaf.svg) MongoDB README

native schema-discovery operator MongoDB!

A hypothetical aggregation stage:
```js
db.users.aggregate([
  {
    $schemaDiscover: {
      includeTypes: true,
      includeNested: true
    }
  }
]);
```

Expected output:
```json
{
  "fields": [
    {
      "name": "name",
      "types": ["string"],
      "presentIn": 100
    },
    {
      "name": "age",
      "types": ["int", "double"],
      "presentIn": 75
    },
    {
      "name": "profession",
      "types": ["string"],
      "presentIn": 20
    }
  ]
}
```

2. What problem would it solve?
We should define the requirements carefully.
Requirement	Expected behaviour
Dynamic fields	Discover all observed fields
Data types	Identify BSON types
Optional fields	Calculate field presence
Multiple types	Report all observed types
Nested documents	Discover nested fields
Arrays	Identify array and element types
Empty collection	Return an empty schema
Sampling	Ideally support sampling or full scan
One particularly important decision: should it inspect every document or sample documents?


For a collection containing 100 million documents, scanning everything just to discover field names could be expensive.

I would propose supporting both:
- mode: "sample" for quick schema discovery.
- mode: "full" for complete field discovery.

3. Where should we implement it?
There are three possible approaches:
Approach	Description
Aggregation stage	Native MongoDB pipeline functionality
Database command	Dedicated schema discovery command
Shell helper	Convenience API implemented using existing aggregation functionality



## Forums

- https://mongodb.com/community/forums/

  Technical questions about using MongoDB.

- https://mongodb.com/community/forums/c/server-dev

  Technical questions about building and developing MongoDB.

## LICENSE

MongoDB is free and the source is available. Versions released prior to October 16, 2018 are
published under the AGPL. All versions released after October 16, 2018, including patch fixes for
prior versions, are published under the
[Server Side Public License (SSPL) v1](LICENSE-Community.txt). See individual files for details
which will specify the license applicable to each file. Files subject to the SSPL will be noted in
their headers.
