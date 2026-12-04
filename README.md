# OpenAPIClient-php

# Description

Content is retrieved using the [Core](#tag-group/core) endpoints. The content references various types of reference data, for which there are dedicated endpoints under the [Reference data](#tag-group/reference-data) section.

**For more information, see Suomi.fi service developer documentation**

- [API and architecture reform](https://kehittajille.suomi.fi/services/servicecatalogue/api-and-architecture-reform)
- [API version 12 changelog](https://kehittajille.suomi.fi/palvelut/palvelutietovaranto/rajapinta-ja-arkkitehtuuriuudistus/asiakastestiympariston-v12-rajapinnan-muutosloki) (in Finnish)
- [Technical documentation for the implementer of the integration (API version 12)](https://kehittajille.suomi.fi/services/servicecatalogue/utilisation-of-fsc-data-and-integrations/technical-documentation-for-the-implementer-of-the-integration-api-version-12)
- [Business rules for the interpretation of API data](https://kehittajille.suomi.fi/services/servicecatalogue/utilisation-of-fsc-data-and-integrations/business-rules-for-the-interpretation-of-api-data)
- [Data model overview for users of FSC data](https://kehittajille.suomi.fi/services/servicecatalogue/utilisation-of-fsc-data-and-integrations/data-model-overview-for-users-of-fsc-data)

## Authentication

API key is required to use the API. On how to create and API key see the [API key user guide](https://kehittajille.suomi.fi/palvelut/palvelutietovaranto/rajapinta-ja-arkkitehtuuriuudistus/api-avaimen-kayttoohje-ptv-rajapintaversio-12)

## Code Generation

When generating code from the api specification make sure the code generator supports [OpenAPI Specification v3.1.1](https://spec.openapis.org/oas/v3.1.1.html). Some code generators only support older versions which typically means they do not know how to process `ref`, `anyOf` or `oneOf` correctly causing code generation to generate same type/class multiple times.

The [OpenAPI Generator](https://openapi-generator.tech/) ([GitHub](https://github.com/OpenAPITools/openapi-generator)) has beta support for OAS v3.1.



## Installation & Usage

### Requirements

PHP 8.1 and later.

### Composer

To install the bindings via [Composer](https://getcomposer.org/), add the following to `composer.json`:

```json
{
  "repositories": [
    {
      "type": "vcs",
      "url": "https://github.com/GIT_USER_ID/GIT_REPO_ID.git"
    }
  ],
  "require": {
    "GIT_USER_ID/GIT_REPO_ID": "*@dev"
  }
}
```

Then run `composer install`

### Manual Installation

Download the files and include `autoload.php`:

```php
<?php
require_once('/path/to/OpenAPIClient-php/vendor/autoload.php');
```

## Getting Started

Please follow the [installation procedure](#installation--usage) and then run the following:

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



// Configure API key authorization: apiKeyHeader
$config = Groteski\PtvClientV12\Configuration::getDefaultConfiguration()->setApiKey('x-api-key', 'YOUR_API_KEY');
// Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
// $config = Groteski\PtvClientV12\Configuration::getDefaultConfiguration()->setApiKeyPrefix('x-api-key', 'Bearer');


$apiInstance = new Groteski\PtvClientV12\Api\ConnectionApi(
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
    $result = $apiInstance->archivedConnections($page, $page_size, $archived_at_or_after, $organization_content_ids);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ConnectionApi->archivedConnections: ', $e->getMessage(), PHP_EOL;
}

```

## API Endpoints

All URIs are relative to *https://api-gw.palvelutietovaranto.suomi.fi*

Class | Method | HTTP request | Description
------------ | ------------- | ------------- | -------------
*ConnectionApi* | [**archivedConnections**](docs/Api/ConnectionApi.md#archivedconnections) | **GET** /api/v12/connection/archived | Get archived connections
*ConnectionApi* | [**getConnection**](docs/Api/ConnectionApi.md#getconnection) | **GET** /api/v12/connection/{serviceContentId}/{serviceChannelContentId} | By service and channel content id:s
*ConnectionApi* | [**searchConnections**](docs/Api/ConnectionApi.md#searchconnections) | **GET** /api/v12/connection/search | Search Connections
*CountriesApi* | [**getCountryCodes**](docs/Api/CountriesApi.md#getcountrycodes) | **GET** /api/v12/country-codes | Paginated list
*GeneralDescriptionApi* | [**archivedGeneralDescriptions**](docs/Api/GeneralDescriptionApi.md#archivedgeneraldescriptions) | **GET** /api/v12/general-description/archived | Get archived general descriptions
*GeneralDescriptionApi* | [**getGeneralDescription**](docs/Api/GeneralDescriptionApi.md#getgeneraldescription) | **GET** /api/v12/general-description/{contentId} | By content id
*GeneralDescriptionApi* | [**searchGeneralDescriptions**](docs/Api/GeneralDescriptionApi.md#searchgeneraldescriptions) | **GET** /api/v12/general-description/search | Search general descriptions
*HealthCheckApi* | [**getLiveness**](docs/Api/HealthCheckApi.md#getliveness) | **GET** /health/liveness | Liveness
*HealthCheckApi* | [**getReadiness**](docs/Api/HealthCheckApi.md#getreadiness) | **GET** /health/readiness | Readiness
*IndustrialClassesApi* | [**getIndustrialClasses**](docs/Api/IndustrialClassesApi.md#getindustrialclasses) | **GET** /api/v12/industrial-classes | Paginated list
*LanguagesApi* | [**getLanguageCodes**](docs/Api/LanguagesApi.md#getlanguagecodes) | **GET** /api/v12/language-codes | Paginated list
*LifeEventsApi* | [**getLifeEvents**](docs/Api/LifeEventsApi.md#getlifeevents) | **GET** /api/v12/life-events | Paginated list
*MunicipalitiesApi* | [**getMunicipalityCodes**](docs/Api/MunicipalitiesApi.md#getmunicipalitycodes) | **GET** /api/v12/municipality-codes | Paginated list
*OntologyTermsApi* | [**getOntologyTerms**](docs/Api/OntologyTermsApi.md#getontologyterms) | **GET** /api/v12/ontology-terms | Paginated list
*OrganizationApi* | [**archivedOrganizations**](docs/Api/OrganizationApi.md#archivedorganizations) | **GET** /api/v12/organization/archived | Get archived organizations
*OrganizationApi* | [**getOrganization**](docs/Api/OrganizationApi.md#getorganization) | **GET** /api/v12/organization/{contentId} | By content id
*OrganizationApi* | [**organizationHierarchy**](docs/Api/OrganizationApi.md#organizationhierarchy) | **GET** /api/v12/organization/hierarchy/{contentId} | Get organization hierarchy tree
*OrganizationApi* | [**searchOrganizations**](docs/Api/OrganizationApi.md#searchorganizations) | **GET** /api/v12/organization/search | Search organizations
*PostalCodesApi* | [**getPostalCodes**](docs/Api/PostalCodesApi.md#getpostalcodes) | **GET** /api/v12/postal-codes | Paginated list
*RegionsApi* | [**getRegionCodes**](docs/Api/RegionsApi.md#getregioncodes) | **GET** /api/v12/region-codes | Paginated list
*ServiceApi* | [**archivedServices**](docs/Api/ServiceApi.md#archivedservices) | **GET** /api/v12/service/archived | Get archived services
*ServiceApi* | [**getService**](docs/Api/ServiceApi.md#getservice) | **GET** /api/v12/service/{contentId} | By content id
*ServiceApi* | [**searchServices**](docs/Api/ServiceApi.md#searchservices) | **GET** /api/v12/service/search | Search services
*ServiceChannelApi* | [**archivedChannels**](docs/Api/ServiceChannelApi.md#archivedchannels) | **GET** /api/v12/service-channel/archived | Get archived service channels
*ServiceChannelApi* | [**getChannel**](docs/Api/ServiceChannelApi.md#getchannel) | **GET** /api/v12/service-channel/{contentId} | Service channel by content id
*ServiceChannelApi* | [**searchChannels**](docs/Api/ServiceChannelApi.md#searchchannels) | **GET** /api/v12/service-channel/search | Search service channels
*ServiceClassesApi* | [**getServiceClasses**](docs/Api/ServiceClassesApi.md#getserviceclasses) | **GET** /api/v12/service-classes | Paginated list
*ServiceCollectionApi* | [**archivedServiceCollections**](docs/Api/ServiceCollectionApi.md#archivedservicecollections) | **GET** /api/v12/service-collection/archived | Get archived service collections
*ServiceCollectionApi* | [**getServiceCollection**](docs/Api/ServiceCollectionApi.md#getservicecollection) | **GET** /api/v12/service-collection/{contentId} | By content id
*ServiceCollectionApi* | [**searchServiceCollections**](docs/Api/ServiceCollectionApi.md#searchservicecollections) | **GET** /api/v12/service-collection/search | Search service collections
*TargetGroupsApi* | [**getTargetGroups**](docs/Api/TargetGroupsApi.md#gettargetgroups) | **GET** /api/v12/target-groups | Paginated list
*WellbeingServicesCountiesApi* | [**getWellbeingServicesCounties**](docs/Api/WellbeingServicesCountiesApi.md#getwellbeingservicescounties) | **GET** /api/v12/wellbeing-services-county-codes | Paginated list

## Models

- [AccessibilityClassificationLevel](docs/Model/AccessibilityClassificationLevel.md)
- [AddressSourceResponse](docs/Model/AddressSourceResponse.md)
- [AllowedConnection](docs/Model/AllowedConnection.md)
- [ArchivedConnectionResponse](docs/Model/ArchivedConnectionResponse.md)
- [ArchivedConnectionsResponse](docs/Model/ArchivedConnectionsResponse.md)
- [ArchivedEntitiesRequest](docs/Model/ArchivedEntitiesRequest.md)
- [ArchivedEntitiesResponse](docs/Model/ArchivedEntitiesResponse.md)
- [ArchivedEntityResponse](docs/Model/ArchivedEntityResponse.md)
- [AreaCodeQueryString](docs/Model/AreaCodeQueryString.md)
- [AreaLimitedAreaRequest](docs/Model/AreaLimitedAreaRequest.md)
- [AreaSearchParams](docs/Model/AreaSearchParams.md)
- [AreaTypesRequest](docs/Model/AreaTypesRequest.md)
- [AreaTypesResponse](docs/Model/AreaTypesResponse.md)
- [BaseChannelLanguageVersionRequest](docs/Model/BaseChannelLanguageVersionRequest.md)
- [BaseChannelRequest](docs/Model/BaseChannelRequest.md)
- [BaseChannelResponse](docs/Model/BaseChannelResponse.md)
- [BaseGeneralDescriptionLanguageVersionResponse](docs/Model/BaseGeneralDescriptionLanguageVersionResponse.md)
- [BaseGeneralDescriptionResponse](docs/Model/BaseGeneralDescriptionResponse.md)
- [BaseOrganizationResponse](docs/Model/BaseOrganizationResponse.md)
- [BaseOrganizationResponseContactAddresses](docs/Model/BaseOrganizationResponseContactAddresses.md)
- [BaseOrganizationResponseLocation](docs/Model/BaseOrganizationResponseLocation.md)
- [BaseServiceLanguageVersionResponse](docs/Model/BaseServiceLanguageVersionResponse.md)
- [BaseServiceRequest](docs/Model/BaseServiceRequest.md)
- [BaseServiceResponse](docs/Model/BaseServiceResponse.md)
- [ChannelResponse](docs/Model/ChannelResponse.md)
- [ChannelSearchResponse](docs/Model/ChannelSearchResponse.md)
- [ChannelType](docs/Model/ChannelType.md)
- [ClosedExceptionalWeekdayHourRequest](docs/Model/ClosedExceptionalWeekdayHourRequest.md)
- [ClosedExceptionalWeekdayHourResponse](docs/Model/ClosedExceptionalWeekdayHourResponse.md)
- [CodeListQueryString](docs/Model/CodeListQueryString.md)
- [CompanyMainOrganizationExternalIdRequest](docs/Model/CompanyMainOrganizationExternalIdRequest.md)
- [CompanyMainOrganizationRequest](docs/Model/CompanyMainOrganizationRequest.md)
- [CompanyOrganizationResponse](docs/Model/CompanyOrganizationResponse.md)
- [CompanySubMainOrganizationExternalIdRequest](docs/Model/CompanySubMainOrganizationExternalIdRequest.md)
- [CompanySubOrganizationRequest](docs/Model/CompanySubOrganizationRequest.md)
- [ConnectionChargeType](docs/Model/ConnectionChargeType.md)
- [ConnectionContactAddresses](docs/Model/ConnectionContactAddresses.md)
- [ConnectionContactAddressesRequest](docs/Model/ConnectionContactAddressesRequest.md)
- [ConnectionLanguageVersionRequest](docs/Model/ConnectionLanguageVersionRequest.md)
- [ConnectionLanguageVersionResponse](docs/Model/ConnectionLanguageVersionResponse.md)
- [ConnectionLanguageVersionsRequest](docs/Model/ConnectionLanguageVersionsRequest.md)
- [ConnectionLanguageVersionsResponse](docs/Model/ConnectionLanguageVersionsResponse.md)
- [ConnectionRequest](docs/Model/ConnectionRequest.md)
- [ConnectionResponse](docs/Model/ConnectionResponse.md)
- [ConnectionSearchRequest](docs/Model/ConnectionSearchRequest.md)
- [ConnectionSearchResponse](docs/Model/ConnectionSearchResponse.md)
- [ContactMethodPriority](docs/Model/ContactMethodPriority.md)
- [ContinuousAlwaysValidServiceHourRequest](docs/Model/ContinuousAlwaysValidServiceHourRequest.md)
- [ContinuousAlwaysValidServiceHourResponse](docs/Model/ContinuousAlwaysValidServiceHourResponse.md)
- [ContinuousDateRangeServiceHourRequest](docs/Model/ContinuousDateRangeServiceHourRequest.md)
- [ContinuousDateRangeServiceHourResponse](docs/Model/ContinuousDateRangeServiceHourResponse.md)
- [ContinuousWeekdaysUntilFurtherNoticeServiceHourReq](docs/Model/ContinuousWeekdaysUntilFurtherNoticeServiceHourReq.md)
- [ContinuousWeekdaysUntilFurtherNoticeServiceHourResponse](docs/Model/ContinuousWeekdaysUntilFurtherNoticeServiceHourResponse.md)
- [CoordinateRequest](docs/Model/CoordinateRequest.md)
- [CoordinateResponse](docs/Model/CoordinateResponse.md)
- [CountryCode](docs/Model/CountryCode.md)
- [CountryCodeResponse](docs/Model/CountryCodeResponse.md)
- [CountryCodesQueryString](docs/Model/CountryCodesQueryString.md)
- [DeliveryAddress](docs/Model/DeliveryAddress.md)
- [DeliveryAddressRequest](docs/Model/DeliveryAddressRequest.md)
- [DeliveryInformationDeliveryAddress](docs/Model/DeliveryInformationDeliveryAddress.md)
- [DeliveryInformationDeliveryAddressRequest](docs/Model/DeliveryInformationDeliveryAddressRequest.md)
- [DomesticPhoneNumberRequest](docs/Model/DomesticPhoneNumberRequest.md)
- [DomesticPhoneNumberResponse](docs/Model/DomesticPhoneNumberResponse.md)
- [EInvoiceAddressResponse](docs/Model/EInvoiceAddressResponse.md)
- [EServiceChannel](docs/Model/EServiceChannel.md)
- [EServiceChannelLanguageVersionRequest](docs/Model/EServiceChannelLanguageVersionRequest.md)
- [EServiceChannelLanguageVersionResponse](docs/Model/EServiceChannelLanguageVersionResponse.md)
- [EServiceChannelLanguageVersionsRequest](docs/Model/EServiceChannelLanguageVersionsRequest.md)
- [EServiceChannelLanguageVersionsResponse](docs/Model/EServiceChannelLanguageVersionsResponse.md)
- [EServiceChannelResponse](docs/Model/EServiceChannelResponse.md)
- [ElectronicIdentification](docs/Model/ElectronicIdentification.md)
- [EmailRequest](docs/Model/EmailRequest.md)
- [EmailResponse](docs/Model/EmailResponse.md)
- [ExceptionalDateRangeServiceHourRequest](docs/Model/ExceptionalDateRangeServiceHourRequest.md)
- [ExceptionalDateRangeServiceHourResponse](docs/Model/ExceptionalDateRangeServiceHourResponse.md)
- [ExceptionalServiceHourOpeningStatus](docs/Model/ExceptionalServiceHourOpeningStatus.md)
- [ExceptionalWeekdayHourTypeRequest](docs/Model/ExceptionalWeekdayHourTypeRequest.md)
- [ExceptionalWeekdayHourTypeResponse](docs/Model/ExceptionalWeekdayHourTypeResponse.md)
- [ExceptionalWeekdayTypeRequest](docs/Model/ExceptionalWeekdayTypeRequest.md)
- [ExceptionalWeekdayTypeResponse](docs/Model/ExceptionalWeekdayTypeResponse.md)
- [ExtendedGeneralDescriptionLanguageVersionResponse](docs/Model/ExtendedGeneralDescriptionLanguageVersionResponse.md)
- [ExternalIdContentIdItem](docs/Model/ExternalIdContentIdItem.md)
- [ExternalIdItem](docs/Model/ExternalIdItem.md)
- [ExternallyIdentifiableEntity](docs/Model/ExternallyIdentifiableEntity.md)
- [FaxNumberRequest](docs/Model/FaxNumberRequest.md)
- [FaxNumberResponse](docs/Model/FaxNumberResponse.md)
- [ForeignAddressRequest](docs/Model/ForeignAddressRequest.md)
- [ForeignAddressRequestAddress](docs/Model/ForeignAddressRequestAddress.md)
- [ForeignAddressResponse](docs/Model/ForeignAddressResponse.md)
- [GeneralDescriptionPermitOrOtherObligationLanguageVersionsResponse](docs/Model/GeneralDescriptionPermitOrOtherObligationLanguageVersionsResponse.md)
- [GeneralDescriptionPermitOrOtherObligationResponse](docs/Model/GeneralDescriptionPermitOrOtherObligationResponse.md)
- [GeneralDescriptionProfessionalQualificationResponse](docs/Model/GeneralDescriptionProfessionalQualificationResponse.md)
- [GeneralDescriptionProfessionalQualificationsLanguageVersionResponse](docs/Model/GeneralDescriptionProfessionalQualificationsLanguageVersionResponse.md)
- [GeneralDescriptionResponse](docs/Model/GeneralDescriptionResponse.md)
- [GeneralDescriptionServiceLanguageVersionsResponse](docs/Model/GeneralDescriptionServiceLanguageVersionsResponse.md)
- [GeneralDescriptionServiceResponse](docs/Model/GeneralDescriptionServiceResponse.md)
- [GeneralDescriptionType](docs/Model/GeneralDescriptionType.md)
- [HolidayHourTypeRequest](docs/Model/HolidayHourTypeRequest.md)
- [HolidayHourTypeResponse](docs/Model/HolidayHourTypeResponse.md)
- [HolidayRequest](docs/Model/HolidayRequest.md)
- [HolidayResponse](docs/Model/HolidayResponse.md)
- [HolidayServiceHourTypeRequest](docs/Model/HolidayServiceHourTypeRequest.md)
- [HolidayServiceHourTypeResponse](docs/Model/HolidayServiceHourTypeResponse.md)
- [IndustrialClass](docs/Model/IndustrialClass.md)
- [IndustrialClassesResponse](docs/Model/IndustrialClassesResponse.md)
- [InternationalPhoneNumberRequest](docs/Model/InternationalPhoneNumberRequest.md)
- [InternationalPhoneNumberResponse](docs/Model/InternationalPhoneNumberResponse.md)
- [LanguageCode](docs/Model/LanguageCode.md)
- [LanguageCodeResponse](docs/Model/LanguageCodeResponse.md)
- [LanguageCodesQueryString](docs/Model/LanguageCodesQueryString.md)
- [LanguageType](docs/Model/LanguageType.md)
- [LanguageVersionFilterParams](docs/Model/LanguageVersionFilterParams.md)
- [LegislationLinkRequest](docs/Model/LegislationLinkRequest.md)
- [LegislationLinkResponse](docs/Model/LegislationLinkResponse.md)
- [LifeEvent](docs/Model/LifeEvent.md)
- [LifeEventsResponse](docs/Model/LifeEventsResponse.md)
- [LimitedArea](docs/Model/LimitedArea.md)
- [LocalizedOrganizationLanguageVersionsRequest](docs/Model/LocalizedOrganizationLanguageVersionsRequest.md)
- [LocalizedOrganizationLanguageVersionsResponse](docs/Model/LocalizedOrganizationLanguageVersionsResponse.md)
- [MatchType](docs/Model/MatchType.md)
- [MigratedContentResponse](docs/Model/MigratedContentResponse.md)
- [MunicipalityCode](docs/Model/MunicipalityCode.md)
- [MunicipalityCodeResponse](docs/Model/MunicipalityCodeResponse.md)
- [MunicipalityMainOrganizationExternalIdRequest](docs/Model/MunicipalityMainOrganizationExternalIdRequest.md)
- [MunicipalityMainOrganizationRequest](docs/Model/MunicipalityMainOrganizationRequest.md)
- [MunicipalityOrganizationArea](docs/Model/MunicipalityOrganizationArea.md)
- [MunicipalityOrganizationAreaRequest](docs/Model/MunicipalityOrganizationAreaRequest.md)
- [MunicipalityOrganizationResponse](docs/Model/MunicipalityOrganizationResponse.md)
- [MunicipalitySubOrganizationExternalIdRequest](docs/Model/MunicipalitySubOrganizationExternalIdRequest.md)
- [MunicipalitySubOrganizationRequest](docs/Model/MunicipalitySubOrganizationRequest.md)
- [NonProfitMainOrganizationExternalIdRequest](docs/Model/NonProfitMainOrganizationExternalIdRequest.md)
- [NonProfitMainOrganizationRequest](docs/Model/NonProfitMainOrganizationRequest.md)
- [NonProfitOrganizationResponse](docs/Model/NonProfitOrganizationResponse.md)
- [NonProfitSubOrganizationExternalIdRequest](docs/Model/NonProfitSubOrganizationExternalIdRequest.md)
- [NonProfitSubOrganizationRequest](docs/Model/NonProfitSubOrganizationRequest.md)
- [NormalServiceHoursTypeRequest](docs/Model/NormalServiceHoursTypeRequest.md)
- [NormalServiceHoursTypeResponse](docs/Model/NormalServiceHoursTypeResponse.md)
- [NotFoundStatusType](docs/Model/NotFoundStatusType.md)
- [NotUsed](docs/Model/NotUsed.md)
- [OntologyTerm](docs/Model/OntologyTerm.md)
- [OntologyTermQueryString](docs/Model/OntologyTermQueryString.md)
- [OntologyTermsResponse](docs/Model/OntologyTermsResponse.md)
- [OpenExceptionalWeekdayHourRequest](docs/Model/OpenExceptionalWeekdayHourRequest.md)
- [OpenExceptionalWeekdayHourResponse](docs/Model/OpenExceptionalWeekdayHourResponse.md)
- [OpeningStatus](docs/Model/OpeningStatus.md)
- [OrganizationContactAddressesRequest](docs/Model/OrganizationContactAddressesRequest.md)
- [OrganizationContactMethodPriority](docs/Model/OrganizationContactMethodPriority.md)
- [OrganizationEmailAddressResponse](docs/Model/OrganizationEmailAddressResponse.md)
- [OrganizationFilterParams](docs/Model/OrganizationFilterParams.md)
- [OrganizationHierarchyResponse](docs/Model/OrganizationHierarchyResponse.md)
- [OrganizationHierarchyResponseEdgesInner](docs/Model/OrganizationHierarchyResponseEdgesInner.md)
- [OrganizationLocationRequest](docs/Model/OrganizationLocationRequest.md)
- [OrganizationResponse](docs/Model/OrganizationResponse.md)
- [OrganizationResponseLanguageVersion](docs/Model/OrganizationResponseLanguageVersion.md)
- [OrganizationType](docs/Model/OrganizationType.md)
- [OtherAddressRequest](docs/Model/OtherAddressRequest.md)
- [OtherAddressResponse](docs/Model/OtherAddressResponse.md)
- [OtherProducerRequest](docs/Model/OtherProducerRequest.md)
- [OtherProducerResponse](docs/Model/OtherProducerResponse.md)
- [Paginated](docs/Model/Paginated.md)
- [PaginationParams](docs/Model/PaginationParams.md)
- [PartialExceptionalWeekRequest](docs/Model/PartialExceptionalWeekRequest.md)
- [PartialExceptionalWeekResponse](docs/Model/PartialExceptionalWeekResponse.md)
- [PartialWeekRequest](docs/Model/PartialWeekRequest.md)
- [PartialWeekResponse](docs/Model/PartialWeekResponse.md)
- [PermitOrOtherObligationLanguageVersionsResponse](docs/Model/PermitOrOtherObligationLanguageVersionsResponse.md)
- [PermitOrOtherObligationServiceLanguageVersionRequest](docs/Model/PermitOrOtherObligationServiceLanguageVersionRequest.md)
- [PermitOrOtherObligationServiceLanguageVersionResponse](docs/Model/PermitOrOtherObligationServiceLanguageVersionResponse.md)
- [PermitOrOtherObligationServiceLanguageVersionsRequest](docs/Model/PermitOrOtherObligationServiceLanguageVersionsRequest.md)
- [PermitOrOtherObligationServiceRequest](docs/Model/PermitOrOtherObligationServiceRequest.md)
- [PermitOrOtherObligationServiceRequestLanguageVersions](docs/Model/PermitOrOtherObligationServiceRequestLanguageVersions.md)
- [PermitOrOtherObligationServiceResponse](docs/Model/PermitOrOtherObligationServiceResponse.md)
- [PermitOrOtherObligationServiceWithExternalIdRequest](docs/Model/PermitOrOtherObligationServiceWithExternalIdRequest.md)
- [PhoneChannelLanguageVersionResponse](docs/Model/PhoneChannelLanguageVersionResponse.md)
- [PhoneChannelLanguageVersionsResponse](docs/Model/PhoneChannelLanguageVersionsResponse.md)
- [PhoneChannelResponse](docs/Model/PhoneChannelResponse.md)
- [PhoneChargeType](docs/Model/PhoneChargeType.md)
- [PhoneNumberRequest](docs/Model/PhoneNumberRequest.md)
- [PhoneNumberResponse](docs/Model/PhoneNumberResponse.md)
- [PostConnectionRequest](docs/Model/PostConnectionRequest.md)
- [PostEServiceChannelExternalIdRequest](docs/Model/PostEServiceChannelExternalIdRequest.md)
- [PostEServiceChannelRequest](docs/Model/PostEServiceChannelRequest.md)
- [PostMainOrganizationExternalIdRequest](docs/Model/PostMainOrganizationExternalIdRequest.md)
- [PostMainOrganizationRequest](docs/Model/PostMainOrganizationRequest.md)
- [PostOfficeBoxAddressRequest](docs/Model/PostOfficeBoxAddressRequest.md)
- [PostOfficeBoxAddressRequestPostOfficeBox](docs/Model/PostOfficeBoxAddressRequestPostOfficeBox.md)
- [PostOfficeBoxAddressResponse](docs/Model/PostOfficeBoxAddressResponse.md)
- [PostOfficeBoxDeliveryAddress](docs/Model/PostOfficeBoxDeliveryAddress.md)
- [PostOfficeBoxDeliveryAddressRequest](docs/Model/PostOfficeBoxDeliveryAddressRequest.md)
- [PostOrganizationLanguageVersion](docs/Model/PostOrganizationLanguageVersion.md)
- [PostOrganizationLanguageVersionContactEmailsInner](docs/Model/PostOrganizationLanguageVersionContactEmailsInner.md)
- [PostOrganizationLanguageVersionContactWebPagesInner](docs/Model/PostOrganizationLanguageVersionContactWebPagesInner.md)
- [PostPrintableFormChannelExternalIdRequest](docs/Model/PostPrintableFormChannelExternalIdRequest.md)
- [PostPrintableFormChannelRequest](docs/Model/PostPrintableFormChannelRequest.md)
- [PostServiceLocationChannelExternalIdRequest](docs/Model/PostServiceLocationChannelExternalIdRequest.md)
- [PostServiceLocationChannelRequest](docs/Model/PostServiceLocationChannelRequest.md)
- [PostServiceRequest](docs/Model/PostServiceRequest.md)
- [PostSubOrganizationExternalIdReques](docs/Model/PostSubOrganizationExternalIdReques.md)
- [PostSubOrganizationRequest](docs/Model/PostSubOrganizationRequest.md)
- [PostTelephoneChannelExternalIdRequest](docs/Model/PostTelephoneChannelExternalIdRequest.md)
- [PostTelephoneChannelRequest](docs/Model/PostTelephoneChannelRequest.md)
- [PostWebPageChannelExternalIdRequest](docs/Model/PostWebPageChannelExternalIdRequest.md)
- [PostWebPageChannelRequest](docs/Model/PostWebPageChannelRequest.md)
- [PostalCode](docs/Model/PostalCode.md)
- [PostalCodeResponse](docs/Model/PostalCodeResponse.md)
- [PostiAddressSourceResponse](docs/Model/PostiAddressSourceResponse.md)
- [PrintableFormChannel](docs/Model/PrintableFormChannel.md)
- [PrintableFormChannelLanguageVersionRequest](docs/Model/PrintableFormChannelLanguageVersionRequest.md)
- [PrintableFormChannelLanguageVersionRequestFormFilesInner](docs/Model/PrintableFormChannelLanguageVersionRequestFormFilesInner.md)
- [PrintableFormChannelLanguageVersionResponse](docs/Model/PrintableFormChannelLanguageVersionResponse.md)
- [PrintableFormChannelLanguageVersionResponseFormFilesInner](docs/Model/PrintableFormChannelLanguageVersionResponseFormFilesInner.md)
- [PrintableFormChannelLanguageVersionsRequest](docs/Model/PrintableFormChannelLanguageVersionsRequest.md)
- [PrintableFormChannelLanguageVersionsResponse](docs/Model/PrintableFormChannelLanguageVersionsResponse.md)
- [PrintableFormChannelResponse](docs/Model/PrintableFormChannelResponse.md)
- [PrintableFormDeliveryInformation](docs/Model/PrintableFormDeliveryInformation.md)
- [PrintableFormPostOfficeBox](docs/Model/PrintableFormPostOfficeBox.md)
- [PrintableFormStreetAddress](docs/Model/PrintableFormStreetAddress.md)
- [ProblemDetailsNotFoundType](docs/Model/ProblemDetailsNotFoundType.md)
- [ProblemDetailsType](docs/Model/ProblemDetailsType.md)
- [ProblemDetailsWithErrorsType](docs/Model/ProblemDetailsWithErrorsType.md)
- [ProducerRequest](docs/Model/ProducerRequest.md)
- [ProducerResponse](docs/Model/ProducerResponse.md)
- [ProducersRequest](docs/Model/ProducersRequest.md)
- [ProducersResponse](docs/Model/ProducersResponse.md)
- [ProfessionalQualificationServiceLanguageVersionRequest](docs/Model/ProfessionalQualificationServiceLanguageVersionRequest.md)
- [ProfessionalQualificationServiceLanguageVersionResponse](docs/Model/ProfessionalQualificationServiceLanguageVersionResponse.md)
- [ProfessionalQualificationServiceLanguageVersionsRequest](docs/Model/ProfessionalQualificationServiceLanguageVersionsRequest.md)
- [ProfessionalQualificationServiceRequest](docs/Model/ProfessionalQualificationServiceRequest.md)
- [ProfessionalQualificationServiceRequestLanguageVersions](docs/Model/ProfessionalQualificationServiceRequestLanguageVersions.md)
- [ProfessionalQualificationServiceResponse](docs/Model/ProfessionalQualificationServiceResponse.md)
- [ProfessionalQualificationServiceWithExternalIdRequest](docs/Model/ProfessionalQualificationServiceWithExternalIdRequest.md)
- [ProfessionalQualificationsLanguageVersionResponse](docs/Model/ProfessionalQualificationsLanguageVersionResponse.md)
- [PublishingTimeFilterParams](docs/Model/PublishingTimeFilterParams.md)
- [PutConnectionRequest](docs/Model/PutConnectionRequest.md)
- [PutEServiceChannelRequest](docs/Model/PutEServiceChannelRequest.md)
- [PutMainOrganizationRequest](docs/Model/PutMainOrganizationRequest.md)
- [PutPrintableFormChannelRequest](docs/Model/PutPrintableFormChannelRequest.md)
- [PutServiceLocationChannelRequest](docs/Model/PutServiceLocationChannelRequest.md)
- [PutServiceRequest](docs/Model/PutServiceRequest.md)
- [PutSubOrganizationRequest](docs/Model/PutSubOrganizationRequest.md)
- [PutTelephoneChannelRequest](docs/Model/PutTelephoneChannelRequest.md)
- [PutWebPageChannelRequest](docs/Model/PutWebPageChannelRequest.md)
- [RegionCode](docs/Model/RegionCode.md)
- [RegionCodeResponse](docs/Model/RegionCodeResponse.md)
- [RegionalMainOrganizationExternalIdRequest](docs/Model/RegionalMainOrganizationExternalIdRequest.md)
- [RegionalMainOrganizationRequest](docs/Model/RegionalMainOrganizationRequest.md)
- [RegionalOrganizationResponse](docs/Model/RegionalOrganizationResponse.md)
- [RegionalSubOrganizationExternalIdRequest](docs/Model/RegionalSubOrganizationExternalIdRequest.md)
- [RegionalSubOrganizationRequest](docs/Model/RegionalSubOrganizationRequest.md)
- [RepetitionEveryYearRequest](docs/Model/RepetitionEveryYearRequest.md)
- [RepetitionInSelectedYearsRequest](docs/Model/RepetitionInSelectedYearsRequest.md)
- [RepetitionTypeRequest](docs/Model/RepetitionTypeRequest.md)
- [RepetitionTypeResponse](docs/Model/RepetitionTypeResponse.md)
- [SearchChannelsRequest](docs/Model/SearchChannelsRequest.md)
- [SearchGeneralDescriptionsRequest](docs/Model/SearchGeneralDescriptionsRequest.md)
- [SearchGeneralDescriptionsResponse](docs/Model/SearchGeneralDescriptionsResponse.md)
- [SearchOrganizationsRequest](docs/Model/SearchOrganizationsRequest.md)
- [SearchOrganizationsResponse](docs/Model/SearchOrganizationsResponse.md)
- [SearchServicesRequest](docs/Model/SearchServicesRequest.md)
- [SelfProducer](docs/Model/SelfProducer.md)
- [ServiceChargeType](docs/Model/ServiceChargeType.md)
- [ServiceClass](docs/Model/ServiceClass.md)
- [ServiceClassesResponse](docs/Model/ServiceClassesResponse.md)
- [ServiceClassificationFilterParms](docs/Model/ServiceClassificationFilterParms.md)
- [ServiceCollectionFilterParams](docs/Model/ServiceCollectionFilterParams.md)
- [ServiceCollectionItem](docs/Model/ServiceCollectionItem.md)
- [ServiceCollectionLanguageVersionRequest](docs/Model/ServiceCollectionLanguageVersionRequest.md)
- [ServiceCollectionLanguageVersionResponse](docs/Model/ServiceCollectionLanguageVersionResponse.md)
- [ServiceCollectionLanguageVersionsRequest](docs/Model/ServiceCollectionLanguageVersionsRequest.md)
- [ServiceCollectionLanguageVersionsResponse](docs/Model/ServiceCollectionLanguageVersionsResponse.md)
- [ServiceCollectionRequest](docs/Model/ServiceCollectionRequest.md)
- [ServiceCollectionResponse](docs/Model/ServiceCollectionResponse.md)
- [ServiceCollectionSearchRequest](docs/Model/ServiceCollectionSearchRequest.md)
- [ServiceCollectionSearchResponse](docs/Model/ServiceCollectionSearchResponse.md)
- [ServiceExternalIdRequest](docs/Model/ServiceExternalIdRequest.md)
- [ServiceFundingType](docs/Model/ServiceFundingType.md)
- [ServiceHoursRequest](docs/Model/ServiceHoursRequest.md)
- [ServiceHoursResponse](docs/Model/ServiceHoursResponse.md)
- [ServiceLanguage](docs/Model/ServiceLanguage.md)
- [ServiceLocationChannel](docs/Model/ServiceLocationChannel.md)
- [ServiceLocationChannelAccessibilityRegisterEditUrlResponse](docs/Model/ServiceLocationChannelAccessibilityRegisterEditUrlResponse.md)
- [ServiceLocationChannelContactAddresses](docs/Model/ServiceLocationChannelContactAddresses.md)
- [ServiceLocationChannelContactAddressesRequest](docs/Model/ServiceLocationChannelContactAddressesRequest.md)
- [ServiceLocationChannelLanguageVersionRequest](docs/Model/ServiceLocationChannelLanguageVersionRequest.md)
- [ServiceLocationChannelLanguageVersionResponse](docs/Model/ServiceLocationChannelLanguageVersionResponse.md)
- [ServiceLocationChannelLanguageVersionsRequest](docs/Model/ServiceLocationChannelLanguageVersionsRequest.md)
- [ServiceLocationChannelLanguageVersionsResponse](docs/Model/ServiceLocationChannelLanguageVersionsResponse.md)
- [ServiceLocationChannelLocation](docs/Model/ServiceLocationChannelLocation.md)
- [ServiceLocationChannelLocationRequest](docs/Model/ServiceLocationChannelLocationRequest.md)
- [ServiceLocationChannelResponse](docs/Model/ServiceLocationChannelResponse.md)
- [ServiceLocationStreetAddressRequest](docs/Model/ServiceLocationStreetAddressRequest.md)
- [ServiceResponse](docs/Model/ServiceResponse.md)
- [ServiceSearchResponse](docs/Model/ServiceSearchResponse.md)
- [ServiceServiceLanguageVersionRequest](docs/Model/ServiceServiceLanguageVersionRequest.md)
- [ServiceServiceLanguageVersionsRequest](docs/Model/ServiceServiceLanguageVersionsRequest.md)
- [ServiceServiceRequest](docs/Model/ServiceServiceRequest.md)
- [ServiceServiceWithExternalIdRequest](docs/Model/ServiceServiceWithExternalIdRequest.md)
- [ServiceType](docs/Model/ServiceType.md)
- [ServiceTypeServiceLanguageVersionsResponse](docs/Model/ServiceTypeServiceLanguageVersionsResponse.md)
- [ServiceTypeServiceResponse](docs/Model/ServiceTypeServiceResponse.md)
- [Signature](docs/Model/Signature.md)
- [SignatureNotRequired](docs/Model/SignatureNotRequired.md)
- [SignatureNotRequiredRequest](docs/Model/SignatureNotRequiredRequest.md)
- [SignatureRequest](docs/Model/SignatureRequest.md)
- [SignatureRequired](docs/Model/SignatureRequired.md)
- [SignatureRequiredRequest](docs/Model/SignatureRequiredRequest.md)
- [SmsNumberRequest](docs/Model/SmsNumberRequest.md)
- [SmsNumberResponse](docs/Model/SmsNumberResponse.md)
- [StateMainOrganizationExternalIdRequest](docs/Model/StateMainOrganizationExternalIdRequest.md)
- [StateMainOrganizationRequest](docs/Model/StateMainOrganizationRequest.md)
- [StateMainOrganizationRequestEInvoiceAddressesInner](docs/Model/StateMainOrganizationRequestEInvoiceAddressesInner.md)
- [StateOrganizationResponse](docs/Model/StateOrganizationResponse.md)
- [StateSubOrganizationExternalIdRequest](docs/Model/StateSubOrganizationExternalIdRequest.md)
- [StateSubOrganizationRequest](docs/Model/StateSubOrganizationRequest.md)
- [StreetAddressDeliveryAddress](docs/Model/StreetAddressDeliveryAddress.md)
- [StreetAddressDeliveryAddressRecipient](docs/Model/StreetAddressDeliveryAddressRecipient.md)
- [StreetAddressDeliveryAddressRequest](docs/Model/StreetAddressDeliveryAddressRequest.md)
- [StreetAddressRequest](docs/Model/StreetAddressRequest.md)
- [StreetAddressRequestStreetName](docs/Model/StreetAddressRequestStreetName.md)
- [StreetAddressResponse](docs/Model/StreetAddressResponse.md)
- [StreetAddressWithAccessibilityInformationResponse](docs/Model/StreetAddressWithAccessibilityInformationResponse.md)
- [SuggestedServiceChannelResponse](docs/Model/SuggestedServiceChannelResponse.md)
- [SupportContactMethodPriority](docs/Model/SupportContactMethodPriority.md)
- [TargetGroup](docs/Model/TargetGroup.md)
- [TargetGroupsResponse](docs/Model/TargetGroupsResponse.md)
- [TelephoneChannel](docs/Model/TelephoneChannel.md)
- [TelephoneChannelLanguageVersionRequest](docs/Model/TelephoneChannelLanguageVersionRequest.md)
- [TelephoneChannelLanguageVersionsRequest](docs/Model/TelephoneChannelLanguageVersionsRequest.md)
- [TelephoneNumberRequest](docs/Model/TelephoneNumberRequest.md)
- [TelephoneNumberResponse](docs/Model/TelephoneNumberResponse.md)
- [UserEnteredAddressSourceResponse](docs/Model/UserEnteredAddressSourceResponse.md)
- [ValidationErrorType](docs/Model/ValidationErrorType.md)
- [VoucherTypesRequest](docs/Model/VoucherTypesRequest.md)
- [VoucherTypesResponse](docs/Model/VoucherTypesResponse.md)
- [VoucherWithAdditionalInformationRequest](docs/Model/VoucherWithAdditionalInformationRequest.md)
- [VoucherWithAdditionalInformationResponse](docs/Model/VoucherWithAdditionalInformationResponse.md)
- [VoucherWithUrlRequest](docs/Model/VoucherWithUrlRequest.md)
- [VoucherWithUrlRequestUrlsInner](docs/Model/VoucherWithUrlRequestUrlsInner.md)
- [VoucherWithUrlResponse](docs/Model/VoucherWithUrlResponse.md)
- [WebAddressNameRequest](docs/Model/WebAddressNameRequest.md)
- [WebAddressNameResponse](docs/Model/WebAddressNameResponse.md)
- [WebAddressRequiredRequest](docs/Model/WebAddressRequiredRequest.md)
- [WebPageChannel](docs/Model/WebPageChannel.md)
- [WebPageChannelLanguageVersionRequest](docs/Model/WebPageChannelLanguageVersionRequest.md)
- [WebPageChannelLanguageVersionResponse](docs/Model/WebPageChannelLanguageVersionResponse.md)
- [WebPageChannelLanguageVersionsRequest](docs/Model/WebPageChannelLanguageVersionsRequest.md)
- [WebPageChannelLanguageVersionsResponse](docs/Model/WebPageChannelLanguageVersionsResponse.md)
- [WebPageChannelResponse](docs/Model/WebPageChannelResponse.md)
- [WebPageRequest](docs/Model/WebPageRequest.md)
- [WebPageResponse](docs/Model/WebPageResponse.md)
- [WebPageWithAdditionalInformationRequest](docs/Model/WebPageWithAdditionalInformationRequest.md)
- [WebPageWithAdditionalInformationResponse](docs/Model/WebPageWithAdditionalInformationResponse.md)
- [WeekTypeRequest](docs/Model/WeekTypeRequest.md)
- [WeekTypeResponse](docs/Model/WeekTypeResponse.md)
- [WeekdayNames](docs/Model/WeekdayNames.md)
- [WeekdayTypeRequest](docs/Model/WeekdayTypeRequest.md)
- [WeekdayTypeRequestHoursInner](docs/Model/WeekdayTypeRequestHoursInner.md)
- [WeekdayTypeResponse](docs/Model/WeekdayTypeResponse.md)
- [WeekdayTypeResponseHoursInner](docs/Model/WeekdayTypeResponseHoursInner.md)
- [WeeklyDateRangeServiceHourRequest](docs/Model/WeeklyDateRangeServiceHourRequest.md)
- [WeeklyDateRangeServiceHourRequestAdditionalInformation](docs/Model/WeeklyDateRangeServiceHourRequestAdditionalInformation.md)
- [WeeklyDateRangeServiceHourRequestHeading](docs/Model/WeeklyDateRangeServiceHourRequestHeading.md)
- [WeeklyDateRangeServiceHourResponse](docs/Model/WeeklyDateRangeServiceHourResponse.md)
- [WeeklyDateRangeServiceHourResponseHeading](docs/Model/WeeklyDateRangeServiceHourResponseHeading.md)
- [WeeklyRepetition](docs/Model/WeeklyRepetition.md)
- [WeeklyUntilFurtherNoticeServiceHour](docs/Model/WeeklyUntilFurtherNoticeServiceHour.md)
- [WeeklyUntilFurtherNoticeServiceHourRequest](docs/Model/WeeklyUntilFurtherNoticeServiceHourRequest.md)
- [WellbeingServicesCountyCode](docs/Model/WellbeingServicesCountyCode.md)
- [WellbeingServicesCountyCodeResponse](docs/Model/WellbeingServicesCountyCodeResponse.md)
- [WholeCountry](docs/Model/WholeCountry.md)
- [WholeCountryExceptAland](docs/Model/WholeCountryExceptAland.md)

## Authorization

Authentication schemes defined for the API:
### bearerAuth

- **Type**: Bearer authentication (JWT)

### apiKeyHeader

- **Type**: API key
- **API key parameter name**: x-api-key
- **Location**: HTTP header


## Tests

To run the tests, use:

```bash
composer install
vendor/bin/phpunit
```

## Author



## About this package

This PHP package is automatically generated by the [OpenAPI Generator](https://openapi-generator.tech) project:

- API version: `0.1.0`
    - Generator version: `7.25.0-SNAPSHOT`
- Build package: `org.openapitools.codegen.languages.PhpClientCodegen`
