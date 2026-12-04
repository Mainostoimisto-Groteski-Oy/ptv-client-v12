# ServiceClassificationFilterParms

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**service_types** | [**\Groteski\PtvClientV12\Model\ServiceType[]**](ServiceType.md) | Filter by comma separated list of service types | [optional]
**industrial_classes** | **string[]** | array, e.g. http://uri.suomi.fi/codelist/jhs/toimiala_1_20080101/code/35 | [optional]
**industrial_classes_match** | [**\Groteski\PtvClientV12\Model\MatchType**](MatchType.md) |  | [optional]
**ontology_terms** | **string[]** | array, e.g. http://www.yso.fi/onto/koko/p37040 | [optional]
**ontology_terms_match** | [**\Groteski\PtvClientV12\Model\MatchType**](MatchType.md) |  | [optional]
**service_classes** | **string[]** | array, e.g. P3.1 | [optional]
**service_classes_match** | [**\Groteski\PtvClientV12\Model\MatchType**](MatchType.md) |  | [optional]
**target_groups** | **string[]** | array, e.g. KR1.1 | [optional]
**target_groups_match** | [**\Groteski\PtvClientV12\Model\MatchType**](MatchType.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
