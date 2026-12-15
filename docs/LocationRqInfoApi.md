# LocationRqInfoApi

All URIs are relative to *https://app.statflo.com*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**locationRqInfoCreate**](LocationRqInfoApi.md#locationrqinfocreate) | **POST** /v4/api/location-rq-info |  |
| [**locationRqInfoDelete**](LocationRqInfoApi.md#locationrqinfodelete) | **DELETE** /v4/api/location-rq-info/{id} |  |
| [**locationRqInfoGet**](LocationRqInfoApi.md#locationrqinfoget) | **GET** /v4/api/location-rq-info/{id} |  |
| [**locationRqInfoSearch**](LocationRqInfoApi.md#locationrqinfosearch) | **GET** /v4/api/location-rq-info |  |
| [**locationRqInfoUpdate**](LocationRqInfoApi.md#locationrqinfoupdate) | **PUT** /v4/api/location-rq-info/{id} |  |



## locationRqInfoCreate

> LocationRqInfo locationRqInfoCreate(locationRqInfoCreate)



Create RQ store info.

### Example

```ts
import {
  Configuration,
  LocationRqInfoApi,
} from '@statflo/statflo-typescript-sdk';
import type { LocationRqInfoCreateRequest } from '@statflo/statflo-typescript-sdk';

async function example() {
  console.log("🚀 Testing @statflo/statflo-typescript-sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: Bearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new LocationRqInfoApi(config);

  const body = {
    // LocationRqInfoCreate (optional)
    locationRqInfoCreate: ...,
  } satisfies LocationRqInfoCreateRequest;

  try {
    const data = await api.locationRqInfoCreate(body);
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
| **locationRqInfoCreate** | [LocationRqInfoCreate](LocationRqInfoCreate.md) |  | [Optional] |

### Return type

[**LocationRqInfo**](LocationRqInfo.md)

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


## locationRqInfoDelete

> locationRqInfoDelete(id)



Remove RQ store info.

### Example

```ts
import {
  Configuration,
  LocationRqInfoApi,
} from '@statflo/statflo-typescript-sdk';
import type { LocationRqInfoDeleteRequest } from '@statflo/statflo-typescript-sdk';

async function example() {
  console.log("🚀 Testing @statflo/statflo-typescript-sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: Bearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new LocationRqInfoApi(config);

  const body = {
    // string
    id: id_example,
  } satisfies LocationRqInfoDeleteRequest;

  try {
    const data = await api.locationRqInfoDelete(body);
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


## locationRqInfoGet

> LocationRqInfo locationRqInfoGet(id)



Retrieve RQ store info.

### Example

```ts
import {
  Configuration,
  LocationRqInfoApi,
} from '@statflo/statflo-typescript-sdk';
import type { LocationRqInfoGetRequest } from '@statflo/statflo-typescript-sdk';

async function example() {
  console.log("🚀 Testing @statflo/statflo-typescript-sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: Bearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new LocationRqInfoApi(config);

  const body = {
    // string
    id: id_example,
  } satisfies LocationRqInfoGetRequest;

  try {
    const data = await api.locationRqInfoGet(body);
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

[**LocationRqInfo**](LocationRqInfo.md)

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


## locationRqInfoSearch

> LocationRqInfoPaginationResponse locationRqInfoSearch(filter, query, page, perPage, sort)



Search RQ store info.

### Example

```ts
import {
  Configuration,
  LocationRqInfoApi,
} from '@statflo/statflo-typescript-sdk';
import type { LocationRqInfoSearchRequest } from '@statflo/statflo-typescript-sdk';

async function example() {
  console.log("🚀 Testing @statflo/statflo-typescript-sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: Bearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new LocationRqInfoApi(config);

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
  } satisfies LocationRqInfoSearchRequest;

  try {
    const data = await api.locationRqInfoSearch(body);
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

[**LocationRqInfoPaginationResponse**](LocationRqInfoPaginationResponse.md)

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


## locationRqInfoUpdate

> LocationRqInfo locationRqInfoUpdate(id, locationRqInfoUpdate)



Update RQ store info.

### Example

```ts
import {
  Configuration,
  LocationRqInfoApi,
} from '@statflo/statflo-typescript-sdk';
import type { LocationRqInfoUpdateRequest } from '@statflo/statflo-typescript-sdk';

async function example() {
  console.log("🚀 Testing @statflo/statflo-typescript-sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: Bearer
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new LocationRqInfoApi(config);

  const body = {
    // string
    id: id_example,
    // LocationRqInfoUpdate (optional)
    locationRqInfoUpdate: ...,
  } satisfies LocationRqInfoUpdateRequest;

  try {
    const data = await api.locationRqInfoUpdate(body);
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
| **locationRqInfoUpdate** | [LocationRqInfoUpdate](LocationRqInfoUpdate.md) |  | [Optional] |

### Return type

[**LocationRqInfo**](LocationRqInfo.md)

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

