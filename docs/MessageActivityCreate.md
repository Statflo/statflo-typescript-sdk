
# MessageActivityCreate


## Properties

Name | Type
------------ | -------------
`messageTo` | string
`messageFrom` | string
`subject` | string
`messageId` | number
`userId` | number
`actionTaken` | string
`messageTemplateId` | string
`source` | string
`id` | number
`type` | number
`accountId` | string
`dateAdded` | Date
`dateCreated` | Date
`dateUpdated` | Date
`recordSource` | string
`recordOwned` | number

## Example

```typescript
import type { MessageActivityCreate } from '@statflo/statflo-typescript-sdk'

// TODO: Update the object below with actual values
const example = {
  "messageTo": null,
  "messageFrom": null,
  "subject": null,
  "messageId": null,
  "userId": null,
  "actionTaken": null,
  "messageTemplateId": null,
  "source": null,
  "id": null,
  "type": null,
  "accountId": null,
  "dateAdded": null,
  "dateCreated": null,
  "dateUpdated": null,
  "recordSource": null,
  "recordOwned": null,
} satisfies MessageActivityCreate

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as MessageActivityCreate
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


