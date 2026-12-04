# Groteski\PtvClientV12\HealthCheckApi



All URIs are relative to https://api-gw.palvelutietovaranto.suomi.fi, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getLiveness()**](HealthCheckApi.md#getLiveness) | **GET** /health/liveness | Liveness |
| [**getReadiness()**](HealthCheckApi.md#getReadiness) | **GET** /health/readiness | Readiness |


## `getLiveness()`

```php
getLiveness(): string
```

Liveness

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new Groteski\PtvClientV12\Api\HealthCheckApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);

try {
    $result = $apiInstance->getLiveness();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling HealthCheckApi->getLiveness: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**string**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getReadiness()`

```php
getReadiness(): string
```

Readiness

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new Groteski\PtvClientV12\Api\HealthCheckApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client()
);

try {
    $result = $apiInstance->getReadiness();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling HealthCheckApi->getReadiness: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**string**

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
