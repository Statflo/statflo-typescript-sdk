
# LocationRqInfoCreate


## Properties

Name | Type
------------ | -------------
`abbreviation` | string
`storeName` | string
`storeType` | string
`locationCode` | string
`channelName` | string
`districtName` | string
`regionName` | string
`address` | string
`city` | string
`stateProv` | string
`zipPostal` | string
`country` | string
`latitude` | string
`longitude` | string
`timezone` | string
`phoneNumber` | string
`faxNumber` | string
`emailAddress` | string
`notes` | string

## Example

```typescript
import type { LocationRqInfoCreate } from '@statflo/statflo-typescript-sdk'

// TODO: Update the object below with actual values
const example = {
  "abbreviation": null,
  "storeName": null,
  "storeType": null,
  "locationCode": null,
  "channelName": null,
  "districtName": null,
  "regionName": null,
  "address": null,
  "city": null,
  "stateProv": null,
  "zipPostal": null,
  "country": null,
  "latitude": null,
  "longitude": null,
  "timezone": null,
  "phoneNumber": null,
  "faxNumber": null,
  "emailAddress": null,
  "notes": null,
} satisfies LocationRqInfoCreate

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as LocationRqInfoCreate
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


