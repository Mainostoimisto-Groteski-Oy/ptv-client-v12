# SearchServicesRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**page** | **int** | Pagination page | [default to 1]
**page_size** | **int** | Pagination page size | [default to 100]
**area_type** | **string** | Area type. \&quot;LimitedArea\&quot; enables the use of municipalities, regions and wellbeingServicesCounties filters. | [optional]
**municipalities** | **string[]** | array, e.g. 091, 086 | [optional]
**regions** | **string[]** | array, e.g. 19 | [optional]
**wellbeing_services_counties** | **string[]** | array, e.g. 09 | [optional]
**municipalities_match** | [**\Groteski\PtvClientV12\Model\MatchType**](MatchType.md) |  | [optional]
**regions_match** | [**\Groteski\PtvClientV12\Model\MatchType**](MatchType.md) |  | [optional]
**wellbeing_services_counties_match** | [**\Groteski\PtvClientV12\Model\MatchType**](MatchType.md) |  | [optional]
**published_at_or_after** | **\DateTime** | string, e.g. 2025-09-22T07:32:52.026Z | [optional]
**organization_content_ids** | **string[]** | Filter by comma separated list of [organization](#tag/organization) content id:s | [optional]
**service_types** | [**\Groteski\PtvClientV12\Model\ServiceType[]**](ServiceType.md) | Filter by comma separated list of service types | [optional]
**industrial_classes** | **string[]** | array, e.g. http://uri.suomi.fi/codelist/jhs/toimiala_1_20080101/code/35 | [optional]
**industrial_classes_match** | [**\Groteski\PtvClientV12\Model\MatchType**](MatchType.md) |  | [optional]
**ontology_terms** | **string[]** | array, e.g. http://www.yso.fi/onto/koko/p37040 | [optional]
**ontology_terms_match** | [**\Groteski\PtvClientV12\Model\MatchType**](MatchType.md) |  | [optional]
**service_classes** | **string[]** | array, e.g. P3.1 | [optional]
**service_classes_match** | [**\Groteski\PtvClientV12\Model\MatchType**](MatchType.md) |  | [optional]
**target_groups** | **string[]** | array, e.g. KR1.1 | [optional]
**target_groups_match** | [**\Groteski\PtvClientV12\Model\MatchType**](MatchType.md) |  | [optional]
**service_collection_content_id** | **string** | Content id type | [optional]
**language_versions** | [**\Groteski\PtvClientV12\Model\LanguageType[]**](LanguageType.md) | Array of language version keys. Language version keys: fi, sv, en, se, smn, sms. | [optional]
**language_versions_match** | [**\Groteski\PtvClientV12\Model\MatchType**](MatchType.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
