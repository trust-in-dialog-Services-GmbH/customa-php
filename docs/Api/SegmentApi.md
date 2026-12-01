# Tid\CustomaPHP\SegmentApi

All URIs are relative to https://www.customa.biz, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**definitionGetV4()**](SegmentApi.md#definitionGetV4) | **GET** /api/v4/segment/{project}/definition | Returns Customer Segment Data. |
| [**segmentCalculationsGetV4()**](SegmentApi.md#segmentCalculationsGetV4) | **GET** /api/v4/segment/{project}/calculations | Returns the segment calculations of a project. |
| [**segmentGroupsGetV4()**](SegmentApi.md#segmentGroupsGetV4) | **GET** /api/v4/segment/{project}/groups | Returns the segments of new and regular customers. |
| [**segmentsGetV4()**](SegmentApi.md#segmentsGetV4) | **GET** /api/v4/segment/{project} | Retrieve Customer Segments. |


## `definitionGetV4()`

```php
definitionGetV4($project, $marketplace): \Tid\CustomaPHP\Model\SegmentDefinition
```

Returns Customer Segment Data.

Pass the marketplace query parameter to read the definition of one sales channel's calculation; without it the default calculation is returned.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure HTTP basic authorization: apiV4BasicAuth
$config = Tid\CustomaPHP\Configuration::getDefaultConfiguration()
              ->setUsername('YOUR_USERNAME')
              ->setPassword('YOUR_PASSWORD');

// Configure Bearer authorization: apiV4Token
$config = Tid\CustomaPHP\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Tid\CustomaPHP\Api\SegmentApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$project = 'project_example'; // string
$marketplace = 'marketplace_example'; // string | Sales channel key of the segment calculation. Omit for the default calculation.

try {
    $result = $apiInstance->definitionGetV4($project, $marketplace);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling SegmentApi->definitionGetV4: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **project** | **string**|  | |
| **marketplace** | **string**| Sales channel key of the segment calculation. Omit for the default calculation. | [optional] |

### Return type

[**\Tid\CustomaPHP\Model\SegmentDefinition**](../Model/SegmentDefinition.md)

### Authorization

[apiV4BasicAuth](../../README.md#apiV4BasicAuth), [apiV4Token](../../README.md#apiV4Token)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `segmentCalculationsGetV4()`

```php
segmentCalculationsGetV4($project): \Tid\CustomaPHP\Model\SegmentCalculationList
```

Returns the segment calculations of a project.

A project can have one calculation per sales channel plus a default calculation, and each has its own raster. The same segment value means something different in each of them, so a client must always evaluate a segment together with its calculation. The Marketplace value of an entry is what the other segment endpoints accept as their marketplace query parameter.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure HTTP basic authorization: apiV4BasicAuth
$config = Tid\CustomaPHP\Configuration::getDefaultConfiguration()
              ->setUsername('YOUR_USERNAME')
              ->setPassword('YOUR_PASSWORD');

// Configure Bearer authorization: apiV4Token
$config = Tid\CustomaPHP\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Tid\CustomaPHP\Api\SegmentApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$project = 'project_example'; // string

try {
    $result = $apiInstance->segmentCalculationsGetV4($project);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling SegmentApi->segmentCalculationsGetV4: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **project** | **string**|  | |

### Return type

[**\Tid\CustomaPHP\Model\SegmentCalculationList**](../Model/SegmentCalculationList.md)

### Authorization

[apiV4BasicAuth](../../README.md#apiV4BasicAuth), [apiV4Token](../../README.md#apiV4Token)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `segmentGroupsGetV4()`

```php
segmentGroupsGetV4($project, $marketplace): \Tid\CustomaPHP\Model\SegmentGroupsV4
```

Returns the segments of new and regular customers.

Which segments belong to new or regular customers depends on the segment definition of the project. The client assigns customers to these groups using their segment. Customers without a calculated segment have an empty segment and are part of neither list.  The split is derived from one calculation's raster, so it only applies to customers of that calculation. Pass the marketplace query parameter to select one; without it the default calculation is returned. A client that evaluates customers across several sales channels needs one call per entry of GET /api/v4/segment/{project}/calculations.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure HTTP basic authorization: apiV4BasicAuth
$config = Tid\CustomaPHP\Configuration::getDefaultConfiguration()
              ->setUsername('YOUR_USERNAME')
              ->setPassword('YOUR_PASSWORD');

// Configure Bearer authorization: apiV4Token
$config = Tid\CustomaPHP\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Tid\CustomaPHP\Api\SegmentApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$project = 'project_example'; // string
$marketplace = 'marketplace_example'; // string | Sales channel key of the segment calculation. Omit for the default calculation.

try {
    $result = $apiInstance->segmentGroupsGetV4($project, $marketplace);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling SegmentApi->segmentGroupsGetV4: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **project** | **string**|  | |
| **marketplace** | **string**| Sales channel key of the segment calculation. Omit for the default calculation. | [optional] |

### Return type

[**\Tid\CustomaPHP\Model\SegmentGroupsV4**](../Model/SegmentGroupsV4.md)

### Authorization

[apiV4BasicAuth](../../README.md#apiV4BasicAuth), [apiV4Token](../../README.md#apiV4Token)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `segmentsGetV4()`

```php
segmentsGetV4($project, $marketplace): \Tid\CustomaPHP\Model\SegmentList
```

Retrieve Customer Segments.

Returns an array of customer segments with their RFM metrics (Recency, Frequency, Monetary) and lifetime value data for customer segmentation and analysis.  A project can have one segment calculation per sales channel, each with its own raster. Pass the marketplace query parameter to select one; without it the default calculation is returned, which is also the answer for a channel that has no calculation of its own. The available values are listed by GET /api/v4/segment/{project}/calculations.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure HTTP basic authorization: apiV4BasicAuth
$config = Tid\CustomaPHP\Configuration::getDefaultConfiguration()
              ->setUsername('YOUR_USERNAME')
              ->setPassword('YOUR_PASSWORD');

// Configure Bearer authorization: apiV4Token
$config = Tid\CustomaPHP\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Tid\CustomaPHP\Api\SegmentApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$project = 'project_example'; // string
$marketplace = 'marketplace_example'; // string | Sales channel key of the segment calculation. Omit for the default calculation.

try {
    $result = $apiInstance->segmentsGetV4($project, $marketplace);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling SegmentApi->segmentsGetV4: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **project** | **string**|  | |
| **marketplace** | **string**| Sales channel key of the segment calculation. Omit for the default calculation. | [optional] |

### Return type

[**\Tid\CustomaPHP\Model\SegmentList**](../Model/SegmentList.md)

### Authorization

[apiV4BasicAuth](../../README.md#apiV4BasicAuth), [apiV4Token](../../README.md#apiV4Token)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
