# AccountExternalIdCreate

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **String** |  | 
**accountId** | **Integer** |  | 
**provider** | **String** |  | 
**fieldName** | [**FieldNameEnum**](#FieldNameEnum) |  | 
**fieldValue** | **String** |  | 
**recordSource** | **String** |  |  [optional]
**dateCreated** | [**OffsetDateTime**](OffsetDateTime.md) |  |  [optional]

<a name="FieldNameEnum"></a>
## Enum: FieldNameEnum
Name | Value
---- | -----
CUSTOMER_ID | &quot;customer_id&quot;
BAN_NO | &quot;ban_no&quot;
CONTRACTNUMBER | &quot;contractnumber&quot;
RQ_BAN_NO | &quot;rq_ban_no&quot;
CLIENT_PROFILE_ID | &quot;client_profile_id&quot;
BAN_NO_SCORECARD | &quot;ban_no_scorecard&quot;
CLIENT_PROFILE_ID_X | &quot;client_profile_id_x&quot;
BAN_NO_CAMPAIGN | &quot;ban_no_campaign&quot;
LEAD_BAN_NO | &quot;lead_ban_no&quot;
CCTR_BAN_NO | &quot;cctr_ban_no&quot;
TEXTKIT_CONTACT_UUID | &quot;textkit_contact_uuid&quot;
