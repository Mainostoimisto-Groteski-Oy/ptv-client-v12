# Groteski\PtvClientV12\GeneralDescriptionApi



All URIs are relative to https://api-gw.palvelutietovaranto.suomi.fi, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**archivedGeneralDescriptions()**](GeneralDescriptionApi.md#archivedGeneralDescriptions) | **GET** /api/v12/general-description/archived | Get archived general descriptions |
| [**getGeneralDescription()**](GeneralDescriptionApi.md#getGeneralDescription) | **GET** /api/v12/general-description/{contentId} | By content id |
| [**searchGeneralDescriptions()**](GeneralDescriptionApi.md#searchGeneralDescriptions) | **GET** /api/v12/general-description/search | Search general descriptions |


## `archivedGeneralDescriptions()`

```php
archivedGeneralDescriptions($page, $page_size, $archived_at_or_after, $organization_content_ids): \Groteski\PtvClientV12\Model\ArchivedEntitiesResponse
```

Get archived general descriptions

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: apiKeyHeader
$config = Groteski\PtvClientV12\Configuration::getDefaultConfiguration()->setApiKey('x-api-key', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = Groteski\PtvClientV12\Configuration::getDefaultConfiguration()->setApiKeyPrefix('x-api-key', 'Bearer');


$apiInstance = new Groteski\PtvClientV12\Api\GeneralDescriptionApi(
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
    $result = $apiInstance->archivedGeneralDescriptions($page, $page_size, $archived_at_or_after, $organization_content_ids);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling GeneralDescriptionApi->archivedGeneralDescriptions: ', $e->getMessage(), PHP_EOL;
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

[**\Groteski\PtvClientV12\Model\ArchivedEntitiesResponse**](../Model/ArchivedEntitiesResponse.md)

### Authorization

[apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getGeneralDescription()`

```php
getGeneralDescription($content_id): \Groteski\PtvClientV12\Model\GeneralDescriptionResponse
```

By content id

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: apiKeyHeader
$config = Groteski\PtvClientV12\Configuration::getDefaultConfiguration()->setApiKey('x-api-key', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = Groteski\PtvClientV12\Configuration::getDefaultConfiguration()->setApiKeyPrefix('x-api-key', 'Bearer');


$apiInstance = new Groteski\PtvClientV12\Api\GeneralDescriptionApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$content_id = 'content_id_example'; // string | Content id type

try {
    $result = $apiInstance->getGeneralDescription($content_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling GeneralDescriptionApi->getGeneralDescription: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **content_id** | **string**| Content id type | |

### Return type

[**\Groteski\PtvClientV12\Model\GeneralDescriptionResponse**](../Model/GeneralDescriptionResponse.md)

### Authorization

[apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `searchGeneralDescriptions()`

```php
searchGeneralDescriptions($page, $page_size, $organization_content_ids, $published_at_or_after, $service_types, $industrial_classes, $industrial_classes_match, $ontology_terms, $ontology_terms_match, $service_classes, $service_classes_match, $target_groups, $target_groups_match, $general_description_types, $general_description_types_match): \Groteski\PtvClientV12\Model\SearchGeneralDescriptionsResponse
```

Search general descriptions

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: apiKeyHeader
$config = Groteski\PtvClientV12\Configuration::getDefaultConfiguration()->setApiKey('x-api-key', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = Groteski\PtvClientV12\Configuration::getDefaultConfiguration()->setApiKeyPrefix('x-api-key', 'Bearer');


$apiInstance = new Groteski\PtvClientV12\Api\GeneralDescriptionApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$page = 1; // int | Pagination page
$page_size = 100; // int | Pagination page size
$organization_content_ids = array('organization_content_ids_example'); // string[] | Filter by comma separated list of [organization](#tag/organization) content id:s
$published_at_or_after = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$service_types = array(new \Groteski\PtvClientV12\Model\\Groteski\PtvClientV12\Model\ServiceType()); // \Groteski\PtvClientV12\Model\ServiceType[] | Filter by comma separated list of service types
$industrial_classes = array('industrial_classes_example'); // string[] | array, e.g. http://uri.suomi.fi/codelist/jhs/toimiala_1_20080101/code/35
$industrial_classes_match = new \Groteski\PtvClientV12\Model\\Groteski\PtvClientV12\Model\MatchType(); // \Groteski\PtvClientV12\Model\MatchType
$ontology_terms = array('ontology_terms_example'); // string[] | array, e.g. http://www.yso.fi/onto/koko/p37040
$ontology_terms_match = new \Groteski\PtvClientV12\Model\\Groteski\PtvClientV12\Model\MatchType(); // \Groteski\PtvClientV12\Model\MatchType
$service_classes = array('service_classes_example'); // string[] | array, e.g. P3.1
$service_classes_match = new \Groteski\PtvClientV12\Model\\Groteski\PtvClientV12\Model\MatchType(); // \Groteski\PtvClientV12\Model\MatchType
$target_groups = array('target_groups_example'); // string[] | array, e.g. KR1.1
$target_groups_match = new \Groteski\PtvClientV12\Model\\Groteski\PtvClientV12\Model\MatchType(); // \Groteski\PtvClientV12\Model\MatchType
$general_description_types = array(new \Groteski\PtvClientV12\Model\\Groteski\PtvClientV12\Model\GeneralDescriptionType()); // \Groteski\PtvClientV12\Model\GeneralDescriptionType[] | General description types for filtering
$general_description_types_match = new \Groteski\PtvClientV12\Model\\Groteski\PtvClientV12\Model\MatchType(); // \Groteski\PtvClientV12\Model\MatchType

try {
    $result = $apiInstance->searchGeneralDescriptions($page, $page_size, $organization_content_ids, $published_at_or_after, $service_types, $industrial_classes, $industrial_classes_match, $ontology_terms, $ontology_terms_match, $service_classes, $service_classes_match, $target_groups, $target_groups_match, $general_description_types, $general_description_types_match);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling GeneralDescriptionApi->searchGeneralDescriptions: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **page** | **int**| Pagination page | [default to 1] |
| **page_size** | **int**| Pagination page size | [default to 100] |
| **organization_content_ids** | [**string[]**](../Model/string.md)| Filter by comma separated list of [organization](#tag/organization) content id:s | [optional] |
| **published_at_or_after** | **\DateTime**|  | [optional] |
| **service_types** | [**\Groteski\PtvClientV12\Model\ServiceType[]**](../Model/\Groteski\PtvClientV12\Model\ServiceType.md)| Filter by comma separated list of service types | [optional] |
| **industrial_classes** | [**string[]**](../Model/string.md)| array, e.g. http://uri.suomi.fi/codelist/jhs/toimiala_1_20080101/code/35 | [optional] |
| **industrial_classes_match** | [**\Groteski\PtvClientV12\Model\MatchType**](../Model/.md)|  | [optional] |
| **ontology_terms** | [**string[]**](../Model/string.md)| array, e.g. http://www.yso.fi/onto/koko/p37040 | [optional] |
| **ontology_terms_match** | [**\Groteski\PtvClientV12\Model\MatchType**](../Model/.md)|  | [optional] |
| **service_classes** | [**string[]**](../Model/string.md)| array, e.g. P3.1 | [optional] |
| **service_classes_match** | [**\Groteski\PtvClientV12\Model\MatchType**](../Model/.md)|  | [optional] |
| **target_groups** | [**string[]**](../Model/string.md)| array, e.g. KR1.1 | [optional] |
| **target_groups_match** | [**\Groteski\PtvClientV12\Model\MatchType**](../Model/.md)|  | [optional] |
| **general_description_types** | [**\Groteski\PtvClientV12\Model\GeneralDescriptionType[]**](../Model/\Groteski\PtvClientV12\Model\GeneralDescriptionType.md)| General description types for filtering | [optional] |
| **general_description_types_match** | [**\Groteski\PtvClientV12\Model\MatchType**](../Model/.md)|  | [optional] |

### Return type

[**\Groteski\PtvClientV12\Model\SearchGeneralDescriptionsResponse**](../Model/SearchGeneralDescriptionsResponse.md)

### Authorization

[apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
