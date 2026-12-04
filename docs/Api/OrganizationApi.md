# Groteski\PtvClientV12\OrganizationApi

An organisation is used as background information explaining which organisation is responsible for a service or a service channel or for providing a service. Each [service](#tag/service) and [service channel](#tag/service-channel) belongs to an organization.

All URIs are relative to https://api-gw.palvelutietovaranto.suomi.fi, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**archivedOrganizations()**](OrganizationApi.md#archivedOrganizations) | **GET** /api/v12/organization/archived | Get archived organizations |
| [**getOrganization()**](OrganizationApi.md#getOrganization) | **GET** /api/v12/organization/{contentId} | By content id |
| [**organizationHierarchy()**](OrganizationApi.md#organizationHierarchy) | **GET** /api/v12/organization/hierarchy/{contentId} | Get organization hierarchy tree |
| [**searchOrganizations()**](OrganizationApi.md#searchOrganizations) | **GET** /api/v12/organization/search | Search organizations |


## `archivedOrganizations()`

```php
archivedOrganizations($page, $page_size, $archived_at_or_after, $organization_content_ids): \Groteski\PtvClientV12\Model\ArchivedEntitiesResponse
```

Get archived organizations

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: apiKeyHeader
$config = Groteski\PtvClientV12\Configuration::getDefaultConfiguration()->setApiKey('x-api-key', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = Groteski\PtvClientV12\Configuration::getDefaultConfiguration()->setApiKeyPrefix('x-api-key', 'Bearer');


$apiInstance = new Groteski\PtvClientV12\Api\OrganizationApi(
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
    $result = $apiInstance->archivedOrganizations($page, $page_size, $archived_at_or_after, $organization_content_ids);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling OrganizationApi->archivedOrganizations: ', $e->getMessage(), PHP_EOL;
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

## `getOrganization()`

```php
getOrganization($content_id): \Groteski\PtvClientV12\Model\OrganizationResponse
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


$apiInstance = new Groteski\PtvClientV12\Api\OrganizationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$content_id = 'content_id_example'; // string

try {
    $result = $apiInstance->getOrganization($content_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling OrganizationApi->getOrganization: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **content_id** | **string**|  | |

### Return type

[**\Groteski\PtvClientV12\Model\OrganizationResponse**](../Model/OrganizationResponse.md)

### Authorization

[apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `organizationHierarchy()`

```php
organizationHierarchy($content_id): \Groteski\PtvClientV12\Model\OrganizationHierarchyResponse
```

Get organization hierarchy tree

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: apiKeyHeader
$config = Groteski\PtvClientV12\Configuration::getDefaultConfiguration()->setApiKey('x-api-key', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = Groteski\PtvClientV12\Configuration::getDefaultConfiguration()->setApiKeyPrefix('x-api-key', 'Bearer');


$apiInstance = new Groteski\PtvClientV12\Api\OrganizationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$content_id = 'content_id_example'; // string

try {
    $result = $apiInstance->organizationHierarchy($content_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling OrganizationApi->organizationHierarchy: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **content_id** | **string**|  | |

### Return type

[**\Groteski\PtvClientV12\Model\OrganizationHierarchyResponse**](../Model/OrganizationHierarchyResponse.md)

### Authorization

[apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `searchOrganizations()`

```php
searchOrganizations($page, $page_size, $area_type, $municipalities, $regions, $wellbeing_services_counties, $municipalities_match, $regions_match, $wellbeing_services_counties_match, $published_at_or_after, $language_versions, $language_versions_match, $business_ids, $organization_types): \Groteski\PtvClientV12\Model\SearchOrganizationsResponse
```

Search organizations

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: apiKeyHeader
$config = Groteski\PtvClientV12\Configuration::getDefaultConfiguration()->setApiKey('x-api-key', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = Groteski\PtvClientV12\Configuration::getDefaultConfiguration()->setApiKeyPrefix('x-api-key', 'Bearer');


$apiInstance = new Groteski\PtvClientV12\Api\OrganizationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$page = 1; // int | Pagination page
$page_size = 100; // int | Pagination page size
$area_type = 'area_type_example'; // string | Area type. \"LimitedArea\" enables the use of municipalities, regions and wellbeingServicesCounties filters.
$municipalities = array('municipalities_example'); // string[] | array, e.g. 091, 086
$regions = array('regions_example'); // string[] | array, e.g. 19
$wellbeing_services_counties = array('wellbeing_services_counties_example'); // string[] | array, e.g. 09
$municipalities_match = new \Groteski\PtvClientV12\Model\\Groteski\PtvClientV12\Model\MatchType(); // \Groteski\PtvClientV12\Model\MatchType
$regions_match = new \Groteski\PtvClientV12\Model\\Groteski\PtvClientV12\Model\MatchType(); // \Groteski\PtvClientV12\Model\MatchType
$wellbeing_services_counties_match = new \Groteski\PtvClientV12\Model\\Groteski\PtvClientV12\Model\MatchType(); // \Groteski\PtvClientV12\Model\MatchType
$published_at_or_after = new \DateTime('2013-10-20T19:20:30+01:00'); // \DateTime
$language_versions = array(new \Groteski\PtvClientV12\Model\\Groteski\PtvClientV12\Model\LanguageType()); // \Groteski\PtvClientV12\Model\LanguageType[] | Array of language version keys. Language version keys: fi, sv, en, se, smn, sms.
$language_versions_match = new \Groteski\PtvClientV12\Model\\Groteski\PtvClientV12\Model\MatchType(); // \Groteski\PtvClientV12\Model\MatchType
$business_ids = array('business_ids_example'); // string[]
$organization_types = array(new \Groteski\PtvClientV12\Model\\Groteski\PtvClientV12\Model\OrganizationType()); // \Groteski\PtvClientV12\Model\OrganizationType[]

try {
    $result = $apiInstance->searchOrganizations($page, $page_size, $area_type, $municipalities, $regions, $wellbeing_services_counties, $municipalities_match, $regions_match, $wellbeing_services_counties_match, $published_at_or_after, $language_versions, $language_versions_match, $business_ids, $organization_types);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling OrganizationApi->searchOrganizations: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **page** | **int**| Pagination page | [default to 1] |
| **page_size** | **int**| Pagination page size | [default to 100] |
| **area_type** | **string**| Area type. \&quot;LimitedArea\&quot; enables the use of municipalities, regions and wellbeingServicesCounties filters. | [optional] |
| **municipalities** | [**string[]**](../Model/string.md)| array, e.g. 091, 086 | [optional] |
| **regions** | [**string[]**](../Model/string.md)| array, e.g. 19 | [optional] |
| **wellbeing_services_counties** | [**string[]**](../Model/string.md)| array, e.g. 09 | [optional] |
| **municipalities_match** | [**\Groteski\PtvClientV12\Model\MatchType**](../Model/.md)|  | [optional] |
| **regions_match** | [**\Groteski\PtvClientV12\Model\MatchType**](../Model/.md)|  | [optional] |
| **wellbeing_services_counties_match** | [**\Groteski\PtvClientV12\Model\MatchType**](../Model/.md)|  | [optional] |
| **published_at_or_after** | **\DateTime**|  | [optional] |
| **language_versions** | [**\Groteski\PtvClientV12\Model\LanguageType[]**](../Model/\Groteski\PtvClientV12\Model\LanguageType.md)| Array of language version keys. Language version keys: fi, sv, en, se, smn, sms. | [optional] |
| **language_versions_match** | [**\Groteski\PtvClientV12\Model\MatchType**](../Model/.md)|  | [optional] |
| **business_ids** | [**string[]**](../Model/string.md)|  | [optional] |
| **organization_types** | [**\Groteski\PtvClientV12\Model\OrganizationType[]**](../Model/\Groteski\PtvClientV12\Model\OrganizationType.md)|  | [optional] |

### Return type

[**\Groteski\PtvClientV12\Model\SearchOrganizationsResponse**](../Model/SearchOrganizationsResponse.md)

### Authorization

[apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
