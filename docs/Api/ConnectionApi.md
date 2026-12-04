# Groteski\PtvClientV12\ConnectionApi

Connection joins [service](#tag/service) and [service channel](#tag/service-channel) together with many to many relationship.  This means that same service can be accessed via multiple channels and same channel can be used for accessing multiple services.  The channels that have &#x60;allowedConnectionType&#x60; set to &#x60;AllOrganizations&#x60; can be connected to any organizations&#39; services.

All URIs are relative to https://api-gw.palvelutietovaranto.suomi.fi, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**archivedConnections()**](ConnectionApi.md#archivedConnections) | **GET** /api/v12/connection/archived | Get archived connections |
| [**getConnection()**](ConnectionApi.md#getConnection) | **GET** /api/v12/connection/{serviceContentId}/{serviceChannelContentId} | By service and channel content id:s |
| [**searchConnections()**](ConnectionApi.md#searchConnections) | **GET** /api/v12/connection/search | Search Connections |


## `archivedConnections()`

```php
archivedConnections($page, $page_size, $archived_at_or_after, $organization_content_ids): \Groteski\PtvClientV12\Model\ArchivedConnectionsResponse
```

Get archived connections

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: apiKeyHeader
$config = Groteski\PtvClientV12\Configuration::getDefaultConfiguration()->setApiKey('x-api-key', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = Groteski\PtvClientV12\Configuration::getDefaultConfiguration()->setApiKeyPrefix('x-api-key', 'Bearer');


$apiInstance = new Groteski\PtvClientV12\Api\ConnectionApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$page = 1; // int | Pagination page
$page_size = 100; // int | Pagination page size
$archived_at_or_after = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$organization_content_ids = array('organization_content_ids_example'); // string[] | Filter by comma separated list of [organization](#tag/organization) content id:s

try {
    $result = $apiInstance->archivedConnections($page, $page_size, $archived_at_or_after, $organization_content_ids);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ConnectionApi->archivedConnections: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **page** | **int**| Pagination page | [default to 1] |
| **page_size** | **int**| Pagination page size | [default to 100] |
| **archived_at_or_after** | **\DateTime**|  | |
| **organization_content_ids** | [**string[]**](../Model/string.md)| Filter by comma separated list of [organization](#tag/organization) content id:s | [optional] |

### Return type

[**\Groteski\PtvClientV12\Model\ArchivedConnectionsResponse**](../Model/ArchivedConnectionsResponse.md)

### Authorization

[apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getConnection()`

```php
getConnection($service_content_id, $service_channel_content_id): \Groteski\PtvClientV12\Model\ConnectionResponse
```

By service and channel content id:s

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: apiKeyHeader
$config = Groteski\PtvClientV12\Configuration::getDefaultConfiguration()->setApiKey('x-api-key', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = Groteski\PtvClientV12\Configuration::getDefaultConfiguration()->setApiKeyPrefix('x-api-key', 'Bearer');


$apiInstance = new Groteski\PtvClientV12\Api\ConnectionApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$service_content_id = 'service_content_id_example'; // string
$service_channel_content_id = 'service_channel_content_id_example'; // string

try {
    $result = $apiInstance->getConnection($service_content_id, $service_channel_content_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ConnectionApi->getConnection: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **service_content_id** | **string**|  | |
| **service_channel_content_id** | **string**|  | |

### Return type

[**\Groteski\PtvClientV12\Model\ConnectionResponse**](../Model/ConnectionResponse.md)

### Authorization

[apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `searchConnections()`

```php
searchConnections($page, $page_size, $published_at_or_after, $service_content_ids, $service_channel_content_ids, $service_organization_content_ids, $service_channel_organization_content_ids, $service_types, $service_channel_types): \Groteski\PtvClientV12\Model\ConnectionSearchResponse
```

Search Connections

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: apiKeyHeader
$config = Groteski\PtvClientV12\Configuration::getDefaultConfiguration()->setApiKey('x-api-key', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = Groteski\PtvClientV12\Configuration::getDefaultConfiguration()->setApiKeyPrefix('x-api-key', 'Bearer');


$apiInstance = new Groteski\PtvClientV12\Api\ConnectionApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$page = 1; // int | Pagination page
$page_size = 100; // int | Pagination page size
$published_at_or_after = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$service_content_ids = array('service_content_ids_example'); // string[]
$service_channel_content_ids = array('service_channel_content_ids_example'); // string[]
$service_organization_content_ids = array('service_organization_content_ids_example'); // string[]
$service_channel_organization_content_ids = array('service_channel_organization_content_ids_example'); // string[]
$service_types = array(new \Groteski\PtvClientV12\Model\\Groteski\PtvClientV12\Model\ServiceType()); // \Groteski\PtvClientV12\Model\ServiceType[]
$service_channel_types = array(new \Groteski\PtvClientV12\Model\\Groteski\PtvClientV12\Model\ChannelType()); // \Groteski\PtvClientV12\Model\ChannelType[]

try {
    $result = $apiInstance->searchConnections($page, $page_size, $published_at_or_after, $service_content_ids, $service_channel_content_ids, $service_organization_content_ids, $service_channel_organization_content_ids, $service_types, $service_channel_types);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ConnectionApi->searchConnections: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **page** | **int**| Pagination page | [default to 1] |
| **page_size** | **int**| Pagination page size | [default to 100] |
| **published_at_or_after** | **\DateTime**|  | [optional] |
| **service_content_ids** | [**string[]**](../Model/string.md)|  | [optional] |
| **service_channel_content_ids** | [**string[]**](../Model/string.md)|  | [optional] |
| **service_organization_content_ids** | [**string[]**](../Model/string.md)|  | [optional] |
| **service_channel_organization_content_ids** | [**string[]**](../Model/string.md)|  | [optional] |
| **service_types** | [**\Groteski\PtvClientV12\Model\ServiceType[]**](../Model/\Groteski\PtvClientV12\Model\ServiceType.md)|  | [optional] |
| **service_channel_types** | [**\Groteski\PtvClientV12\Model\ChannelType[]**](../Model/\Groteski\PtvClientV12\Model\ChannelType.md)|  | [optional] |

### Return type

[**\Groteski\PtvClientV12\Model\ConnectionSearchResponse**](../Model/ConnectionSearchResponse.md)

### Authorization

[apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
