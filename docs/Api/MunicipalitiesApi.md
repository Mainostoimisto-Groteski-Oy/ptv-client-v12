# Groteski\PtvClientV12\MunicipalitiesApi

Municipalities endpoints

All URIs are relative to https://api-gw.palvelutietovaranto.suomi.fi, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getMunicipalityCodes()**](MunicipalitiesApi.md#getMunicipalityCodes) | **GET** /api/v12/municipality-codes | Paginated list |


## `getMunicipalityCodes()`

```php
getMunicipalityCodes($page, $page_size, $is_valid, $codes, $name): \Groteski\PtvClientV12\Model\MunicipalityCodeResponse
```

Paginated list

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure API key authorization: apiKeyHeader
$config = Groteski\PtvClientV12\Configuration::getDefaultConfiguration()->setApiKey('x-api-key', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = Groteski\PtvClientV12\Configuration::getDefaultConfiguration()->setApiKeyPrefix('x-api-key', 'Bearer');


$apiInstance = new Groteski\PtvClientV12\Api\MunicipalitiesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$page = 1; // int | Pagination page
$page_size = 100; // int | Pagination page size
$is_valid = True; // bool | Validity of the code used for the filter
$codes = array('codes_example'); // string[] | List of codes to filter by
$name = 'name_example'; // string | Filter by name or part of the name

try {
    $result = $apiInstance->getMunicipalityCodes($page, $page_size, $is_valid, $codes, $name);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling MunicipalitiesApi->getMunicipalityCodes: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **page** | **int**| Pagination page | [default to 1] |
| **page_size** | **int**| Pagination page size | [default to 100] |
| **is_valid** | **bool**| Validity of the code used for the filter | [optional] |
| **codes** | [**string[]**](../Model/string.md)| List of codes to filter by | [optional] |
| **name** | **string**| Filter by name or part of the name | [optional] |

### Return type

[**\Groteski\PtvClientV12\Model\MunicipalityCodeResponse**](../Model/MunicipalityCodeResponse.md)

### Authorization

[apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
