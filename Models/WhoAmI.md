# WhoAmI
## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**clientUnderscoreip** | [**String**](string.md) | The request client IP address as determined by Conjur. This same IP address appears in application logs and audit logs. | [optional] [default to null]
**userUnderscoreagent** | [**String**](string.md) | The incoming request HTTP user agent header. | [optional] [default to null]
**account** | [**String**](string.md) | The account attribute of the client provided access token. | [optional] [default to null]
**username** | [**String**](string.md) | The username attribute of the provided access token. | [optional] [default to null]
**tokenUnderscoreissuedUnderscoreat** | [**String**](string.md) | The issued timestamp, that is, when the provided access token was created (iat field in the JWT) | [optional] [default to null]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

