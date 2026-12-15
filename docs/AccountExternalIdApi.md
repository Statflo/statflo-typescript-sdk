# AccountExternalIdApi

All URIs are relative to *https://app.statflo.com*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**accountExternalIdCreate**](AccountExternalIdApi.md#accountexternalidcreate) | **POST** /v4/api/account-external-id |  |
| [**accountExternalIdDelete**](AccountExternalIdApi.md#accountexternaliddelete) | **DELETE** /v4/api/account-external-id/{id} |  |
| [**accountExternalIdGet**](AccountExternalIdApi.md#accountexternalidget) | **GET** /v4/api/account-external-id/{id} |  |
| [**accountExternalIdSearch**](AccountExternalIdApi.md#accountexternalidsearch) | **GET** /v4/api/account-external-id |  |
| [**accountExternalIdUpdate**](AccountExternalIdApi.md#accountexternalidupdate) | **PUT** /v4/api/account-external-id/{id} |  |



## accountExternalIdCreate

> AccountExternalId accountExternalIdCreate(accountExternalIdCreate)



Create an Account External id.

### Example

```ts
import {
  Configuration,
  AccountExternalIdApi,
} from '@statflo/statflo-typescript-sdk';
import type { AccountExternalIdCreateRequest } from '@statflo/statflo-typescript-sdk';

async function example() {
  console.log("🚀 Testing @statflo/statflo-typescript-sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: Bearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new AccountExternalIdApi(config);

  const body = {
    // AccountExternalIdCreate (optional)
    accountExternalIdCreate: ...,
  } satisfies AccountExternalIdCreateRequest;

  try {
    const data = await api.accountExternalIdCreate(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **accountExternalIdCreate** | [AccountExternalIdCreate](AccountExternalIdCreate.md) |  | [Optional] |

### Return type

[**AccountExternalId**](AccountExternalId.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Success |  -  |
| **400** | Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## accountExternalIdDelete

> accountExternalIdDelete(id)



Remove an Account External id.

### Example

```ts
import {
  Configuration,
  AccountExternalIdApi,
} from '@statflo/statflo-typescript-sdk';
import type { AccountExternalIdDeleteRequest } from '@statflo/statflo-typescript-sdk';

async function example() {
  console.log("🚀 Testing @statflo/statflo-typescript-sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: Bearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new AccountExternalIdApi(config);

  const body = {
    // string
    id: id_example,
  } satisfies AccountExternalIdDeleteRequest;

  try {
    const data = await api.accountExternalIdDelete(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | `string` |  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | Success |  -  |
| **400** | Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## accountExternalIdGet

> AccountExternalId accountExternalIdGet(id)



Retrieve an Account External id.

### Example

```ts
import {
  Configuration,
  AccountExternalIdApi,
} from '@statflo/statflo-typescript-sdk';
import type { AccountExternalIdGetRequest } from '@statflo/statflo-typescript-sdk';

async function example() {
  console.log("🚀 Testing @statflo/statflo-typescript-sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: Bearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new AccountExternalIdApi(config);

  const body = {
    // string
    id: id_example,
  } satisfies AccountExternalIdGetRequest;

  try {
    const data = await api.accountExternalIdGet(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | `string` |  | [Defaults to `undefined`] |

### Return type

[**AccountExternalId**](AccountExternalId.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Success |  -  |
| **400** | Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## accountExternalIdSearch

> AccountExternalIdPaginationResponse accountExternalIdSearch(filter, query, page, perPage, sort)



Search Account External ids.

### Example

```ts
import {
  Configuration,
  AccountExternalIdApi,
} from '@statflo/statflo-typescript-sdk';
import type { AccountExternalIdSearchRequest } from '@statflo/statflo-typescript-sdk';

async function example() {
  console.log("🚀 Testing @statflo/statflo-typescript-sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: Bearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new AccountExternalIdApi(config);

  const body = {
    // { [key: string]: any; } (optional)
    filter: Object,
    // string (optional)
    query: query_example,
    // number (optional)
    page: 56,
    // number (optional)
    perPage: 56,
    // string (optional)
    sort: sort_example,
  } satisfies AccountExternalIdSearchRequest;

  try {
    const data = await api.accountExternalIdSearch(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **filter** | `{ [key: string]: any; }` |  | [Optional] |
| **query** | `string` |  | [Optional] [Defaults to `undefined`] |
| **page** | `number` |  | [Optional] [Defaults to `undefined`] |
| **perPage** | `number` |  | [Optional] [Defaults to `undefined`] |
| **sort** | `string` |  | [Optional] [Defaults to `undefined`] |

### Return type

[**AccountExternalIdPaginationResponse**](AccountExternalIdPaginationResponse.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Success |  -  |
| **400** | Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## accountExternalIdUpdate

> AccountExternalId accountExternalIdUpdate(id, accountExternalIdUpdate)



Update an Account External id.

### Example

```ts
import {
  Configuration,
  AccountExternalIdApi,
} from '@statflo/statflo-typescript-sdk';
import type { AccountExternalIdUpdateRequest } from '@statflo/statflo-typescript-sdk';

async function example() {
  console.log("🚀 Testing @statflo/statflo-typescript-sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: Bearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new AccountExternalIdApi(config);

  const body = {
    // string
    id: id_example,
    // AccountExternalIdUpdate (optional)
    accountExternalIdUpdate: ...,
  } satisfies AccountExternalIdUpdateRequest;

  try {
    const data = await api.accountExternalIdUpdate(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | `string` |  | [Defaults to `undefined`] |
| **accountExternalIdUpdate** | [AccountExternalIdUpdate](AccountExternalIdUpdate.md) |  | [Optional] |

### Return type

[**AccountExternalId**](AccountExternalId.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Success |  -  |
| **400** | Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)

