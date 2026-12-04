# ConnectionSearchRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**page** | **int** | Pagination page | [default to 1]
**page_size** | **int** | Pagination page size | [default to 100]
**published_at_or_after** | **\DateTime** | string, e.g. 2025-09-22T07:32:52.026Z | [optional]
**service_content_ids** | **string[]** |  | [optional]
**service_channel_content_ids** | **string[]** |  | [optional]
**service_organization_content_ids** | **string[]** |  | [optional]
**service_channel_organization_content_ids** | **string[]** |  | [optional]
**service_types** | [**\Groteski\PtvClientV12\Model\ServiceType[]**](ServiceType.md) |  | [optional]
**service_channel_types** | [**\Groteski\PtvClientV12\Model\ChannelType[]**](ChannelType.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
