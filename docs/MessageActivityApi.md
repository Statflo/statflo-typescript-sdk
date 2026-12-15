# MessageActivityApi

All URIs are relative to *https://app.statflo.com*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**messageActivityCreate**](MessageActivityApi.md#messageactivitycreate) | **POST** /v4/api/message-activity |  |
| [**messageActivityDelete**](MessageActivityApi.md#messageactivitydelete) | **DELETE** /v4/api/message-activity/{id} |  |
| [**messageActivityGet**](MessageActivityApi.md#messageactivityget) | **GET** /v4/api/message-activity/{id} |  |
| [**messageActivitySearch**](MessageActivityApi.md#messageactivitysearch) | **GET** /v4/api/message-activity |  |
| [**messageActivityUpdate**](MessageActivityApi.md#messageactivityupdate) | **PUT** /v4/api/message-activity/{id} |  |



## messageActivityCreate

> MessageActivity messageActivityCreate(messageActivityCreate)



Create message activity

### Example

```ts
import {
  Configuration,
  MessageActivityApi,
} from '@statflo/statflo-typescript-sdk';
import type { MessageActivityCreateRequest } from '@statflo/statflo-typescript-sdk';

async function example() {
  console.log("🚀 Testing @statflo/statflo-typescript-sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: Bearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new MessageActivityApi(config);

  const body = {
    // MessageActivityCreate (optional)
    messageActivityCreate: ...,
  } satisfies MessageActivityCreateRequest;

  try {
    const data = await api.messageActivityCreate(body);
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
| **messageActivityCreate** | [MessageActivityCreate](MessageActivityCreate.md) |  | [Optional] |

### Return type

[**MessageActivity**](MessageActivity.md)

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


## messageActivityDelete

> messageActivityDelete(id)



Remove a message activity

### Example

```ts
import {
  Configuration,
  MessageActivityApi,
} from '@statflo/statflo-typescript-sdk';
import type { MessageActivityDeleteRequest } from '@statflo/statflo-typescript-sdk';

async function example() {
  console.log("🚀 Testing @statflo/statflo-typescript-sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: Bearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new MessageActivityApi(config);

  const body = {
    // string
    id: id_example,
  } satisfies MessageActivityDeleteRequest;

  try {
    const data = await api.messageActivityDelete(body);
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


## messageActivityGet

> MessageActivity messageActivityGet(id)



Retrieve a message activity

### Example

```ts
import {
  Configuration,
  MessageActivityApi,
} from '@statflo/statflo-typescript-sdk';
import type { MessageActivityGetRequest } from '@statflo/statflo-typescript-sdk';

async function example() {
  console.log("🚀 Testing @statflo/statflo-typescript-sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: Bearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new MessageActivityApi(config);

  const body = {
    // string
    id: id_example,
  } satisfies MessageActivityGetRequest;

  try {
    const data = await api.messageActivityGet(body);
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

[**MessageActivity**](MessageActivity.md)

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


## messageActivitySearch

> MessageActivityPaginationResponse messageActivitySearch(filter, query, page, perPage, sort)



Search message activity

### Example

```ts
import {
  Configuration,
  MessageActivityApi,
} from '@statflo/statflo-typescript-sdk';
import type { MessageActivitySearchRequest } from '@statflo/statflo-typescript-sdk';

async function example() {
  console.log("🚀 Testing @statflo/statflo-typescript-sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: Bearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new MessageActivityApi(config);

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
  } satisfies MessageActivitySearchRequest;

  try {
    const data = await api.messageActivitySearch(body);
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

[**MessageActivityPaginationResponse**](MessageActivityPaginationResponse.md)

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


## messageActivityUpdate

> MessageActivity messageActivityUpdate(id, messageActivityUpdate)



Update a message activity

### Example

```ts
import {
  Configuration,
  MessageActivityApi,
} from '@statflo/statflo-typescript-sdk';
import type { MessageActivityUpdateRequest } from '@statflo/statflo-typescript-sdk';

async function example() {
  console.log("🚀 Testing @statflo/statflo-typescript-sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: Bearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new MessageActivityApi(config);

  const body = {
    // string
    id: id_example,
    // MessageActivityUpdate (optional)
    messageActivityUpdate: ...,
  } satisfies MessageActivityUpdateRequest;

  try {
    const data = await api.messageActivityUpdate(body);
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
| **messageActivityUpdate** | [MessageActivityUpdate](MessageActivityUpdate.md) |  | [Optional] |

### Return type

[**MessageActivity**](MessageActivity.md)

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

