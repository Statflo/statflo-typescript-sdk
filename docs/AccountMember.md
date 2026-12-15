
# AccountMember


## Properties

Name | Type
------------ | -------------
`id` | number
`accountId` | string
`phoneNumber` | string
`accountType` | string
`language` | string
`accountName` | string
`accountMemberName` | string
`service` | string
`product` | string
`serviceStartDate` | Date
`serviceEndDate` | Date
`dealer` | [Dealer](Dealer.md)
`locationId` | string
`dateCreated` | Date
`tradeIn` | string
`imei` | string
`esnDec` | string
`eduf` | number
`contactTerm` | number
`contactMonthsLeft` | number
`units` | string
`streetNumber` | string
`streetName` | string
`unitType` | string
`unit` | string
`poBox` | string
`rr` | string
`city` | string
`province` | string
`postalCode` | string
`homePhone` | string
`businessPhone` | string
`businessExtensions` | string
`email` | string
`status` | boolean
`avgDataUsage` | number
`avgMinutesUsage` | number
`avgLongDistanceUsage` | number
`avgRoamingUsage` | number
`avgDataOverage` | number
`avgMinsOverage` | number
`avgLdOverage` | number
`avgRoamOverage` | number
`campaignType` | string
`campaignId` | string
`avgRpu` | number
`tab` | number
`tabCharge` | number
`tabDate` | Date
`source` | string
`sourceId` | number
`customerExternalId` | string
`oldBan` | string
`salesforceLineId` | string
`byodCustomer` | string
`prepaid` | string
`subscriberId` | string
`portInCarrierId` | number
`portInCarrierName` | string
`createdAt` | Date
`dateUpdated` | Date

## Example

```typescript
import type { AccountMember } from '@statflo/statflo-typescript-sdk'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "accountId": null,
  "phoneNumber": null,
  "accountType": null,
  "language": null,
  "accountName": null,
  "accountMemberName": null,
  "service": null,
  "product": null,
  "serviceStartDate": null,
  "serviceEndDate": null,
  "dealer": null,
  "locationId": null,
  "dateCreated": null,
  "tradeIn": null,
  "imei": null,
  "esnDec": null,
  "eduf": null,
  "contactTerm": null,
  "contactMonthsLeft": null,
  "units": null,
  "streetNumber": null,
  "streetName": null,
  "unitType": null,
  "unit": null,
  "poBox": null,
  "rr": null,
  "city": null,
  "province": null,
  "postalCode": null,
  "homePhone": null,
  "businessPhone": null,
  "businessExtensions": null,
  "email": null,
  "status": null,
  "avgDataUsage": null,
  "avgMinutesUsage": null,
  "avgLongDistanceUsage": null,
  "avgRoamingUsage": null,
  "avgDataOverage": null,
  "avgMinsOverage": null,
  "avgLdOverage": null,
  "avgRoamOverage": null,
  "campaignType": null,
  "campaignId": null,
  "avgRpu": null,
  "tab": null,
  "tabCharge": null,
  "tabDate": null,
  "source": null,
  "sourceId": null,
  "customerExternalId": null,
  "oldBan": null,
  "salesforceLineId": null,
  "byodCustomer": null,
  "prepaid": null,
  "subscriberId": null,
  "portInCarrierId": null,
  "portInCarrierName": null,
  "createdAt": null,
  "dateUpdated": null,
} satisfies AccountMember

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as AccountMember
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


