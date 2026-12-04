# SearchGeneralDescriptionsRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**page** | **int** | Pagination page | [default to 1]
**page_size** | **int** | Pagination page size | [default to 100]
**organization_content_ids** | **string[]** | Filter by comma separated list of [organization](#tag/organization) content id:s | [optional]
**published_at_or_after** | **\DateTime** | string, e.g. 2025-09-22T07:32:52.026Z | [optional]
**service_types** | [**\Groteski\PtvClientV12\Model\ServiceType[]**](ServiceType.md) | Filter by comma separated list of service types | [optional]
**industrial_classes** | **string[]** | array, e.g. http://uri.suomi.fi/codelist/jhs/toimiala_1_20080101/code/35 | [optional]
**industrial_classes_match** | [**\Groteski\PtvClientV12\Model\MatchType**](MatchType.md) |  | [optional]
**ontology_terms** | **string[]** | array, e.g. http://www.yso.fi/onto/koko/p37040 | [optional]
**ontology_terms_match** | [**\Groteski\PtvClientV12\Model\MatchType**](MatchType.md) |  | [optional]
**service_classes** | **string[]** | array, e.g. P3.1 | [optional]
**service_classes_match** | [**\Groteski\PtvClientV12\Model\MatchType**](MatchType.md) |  | [optional]
**target_groups** | **string[]** | array, e.g. KR1.1 | [optional]
**target_groups_match** | [**\Groteski\PtvClientV12\Model\MatchType**](MatchType.md) |  | [optional]
**general_description_types** | [**\Groteski\PtvClientV12\Model\GeneralDescriptionType[]**](GeneralDescriptionType.md) | General description types for filtering | [optional]
**general_description_types_match** | [**\Groteski\PtvClientV12\Model\MatchType**](MatchType.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
