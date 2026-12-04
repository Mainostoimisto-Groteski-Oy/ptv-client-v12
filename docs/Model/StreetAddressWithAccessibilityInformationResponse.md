# StreetAddressWithAccessibilityInformationResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**address_source** | [**\Groteski\PtvClientV12\Model\AddressSourceResponse**](AddressSourceResponse.md) |  |
**street_name** | [**\Groteski\PtvClientV12\Model\WeeklyDateRangeServiceHourResponseHeading**](WeeklyDateRangeServiceHourResponseHeading.md) |  |
**address_detail** | **string** |  |
**postal_code** | **string** |  |
**municipality_code** | **string** | Municipality code |
**coordinates** | [**\Groteski\PtvClientV12\Model\CoordinateResponse[]**](CoordinateResponse.md) |  |
**additional_information** | [**\Groteski\PtvClientV12\Model\WeeklyDateRangeServiceHourResponseHeading**](WeeklyDateRangeServiceHourResponseHeading.md) |  |
**accessibility_register_service_point_id** | **string** | Accessibility register service point id.  Service point id for usage with the City Platform API of the City of Helsinki. (https://kaupunkialustana.hel.fi/tpr-rajapinnat/)  Replace &#x60;{accessibilityRegisterServicePointId}&#x60; with the value from the response.  - [Service point information](https://tpr.hel.fi/kapaesteettomyys/api/v1/servicepoints/d26b5f28-41c6-40a3-99f9-a1b762cc8191/{accessibilityRegisterServicePointId}/) - [Entrance information](https://tpr.hel.fi/kapaesteettomyys/api/v1/servicepoints/d26b5f28-41c6-40a3-99f9-a1b762cc8191/{accessibilityRegisterServicePointId}/entrances/) - [Accessibility sentences](https://tpr.hel.fi/kapaesteettomyys/api/v1/accessibility/servicepoints/d26b5f28-41c6-40a3-99f9-a1b762cc8191/{accessibilityRegisterServicePointId}/sentences/)  For more information see: [Suomi.fi processing rules](https://kehittajille.suomi.fi/palvelut/palvelutietovaranto/rajapinta-ja-arkkitehtuuriuudistus/kasittelysaannot-rajapintatiedon-tulkintaan) |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
