# Groteski\PtvClientV12\CountriesApi

Countries endpoints

All URIs are relative to https://api-gw.palvelutietovaranto.suomi.fi, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getCountryCodes()**](CountriesApi.md#getCountryCodes) | **GET** /api/v12/country-codes | Paginated list |


## `getCountryCodes()`

```php
getCountryCodes($page, $page_size, $codes, $name, $is_valid): \Groteski\PtvClientV12\Model\CountryCodeResponse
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


$apiInstance = new Groteski\PtvClientV12\Api\CountriesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$page = 1; // int | Pagination page
$page_size = 100; // int | Pagination page size
$codes = array('codes_example'); // string[]
$name = 'name_example'; // string | Filter by country code name or partial name
$is_valid = True; // bool | Validity of the country code used for the filter

try {
    $result = $apiInstance->getCountryCodes($page, $page_size, $codes, $name, $is_valid);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling CountriesApi->getCountryCodes: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **page** | **int**| Pagination page | [default to 1] |
| **page_size** | **int**| Pagination page size | [default to 100] |
| **codes** | [**string[]**](../Model/string.md)|  | [optional] |
| **name** | **string**| Filter by country code name or partial name | [optional] |
| **is_valid** | **bool**| Validity of the country code used for the filter | [optional] |

### Return type

[**\Groteski\PtvClientV12\Model\CountryCodeResponse**](../Model/CountryCodeResponse.md)

### Authorization

[apiKeyHeader](../../README.md#apiKeyHeader)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
