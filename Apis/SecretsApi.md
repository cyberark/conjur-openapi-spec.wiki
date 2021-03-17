# SecretsApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**createVariable**](SecretsApi#createVariable) | **POST** /secrets/{account}/{kind}/{identifier} | Creates a secret value within the specified variable.
[**getVariable**](SecretsApi#getVariable) | **GET** /secrets/{account}/{kind}/{identifier} | Fetches the value of a secret from the specified Variable.
[**getVariables**](SecretsApi#getVariables) | **GET** /secrets | Fetch multiple secrets


<a name="createVariable"></a>
# **createVariable**
> createVariable(account, kind, identifier, expirations, body)

Creates a secret value within the specified variable.

Creates a secret value within the specified Variable.  Note: Conjur will allow you to add a secret to any resource, but the best practice is to store and retrieve secret data only using Variable resources.

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account** | **String**| Organization account name | [default to null]
 **kind** | **String**| Type of resource - in almost all cases this should be `variable` | [default to null]
 **identifier** | **String**| URL-encoded variable ID | [default to null]
 **expirations** | **String**| Tells the server to reset the variables expiration date | [optional] [default to null]
 **body** | **File**| Secret data | [optional]

### Return type

null (empty response body)

### Authorization

[conjurAuth](Home#conjurAuth)

### HTTP request headers

- **Content-Type**: text/plain
- **Accept**: Not defined

<a name="getVariable"></a>
# **getVariable**
> String getVariable(account, kind, identifier, version)

Fetches the value of a secret from the specified Variable.

Fetches the value of a secret from the specified Variable. The latest version will be retrieved unless the version parameter is specified. The twenty most recent secret versions are retained.  The secret data is returned in the response body.  Note: Conjur will allow you to add a secret to any resource, but the best practice is to store and retrieve secret data only using Variable resources.

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account** | **String**| Organization account name | [default to null]
 **kind** | **String**| Type of resource - in almost all cases this should be `variable` | [default to null]
 **identifier** | **String**| URL-encoded variable ID | [default to null]
 **version** | **Integer**| (**Optional**) Version you want to retrieve (Conjur keeps the last 20 versions of a secret) | [optional] [default to null]

### Return type

[**String**](string)

### Authorization

[conjurAuth](Home#conjurAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain

<a name="getVariables"></a>
# **getVariables**
> Object getVariables(variableIds, acceptEncoding)

Fetch multiple secrets

Fetches multiple secret values in one invocation. It’s faster to fetch secrets in batches than to fetch them one at a time.

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **variableIds** | **String**| Comma-delimited, URL-encoded resource IDs of the variables. | [default to null]
 **acceptEncoding** | **String**| Set the encoding of the response object | [optional] [default to null] [enum: base64]

### Return type

[**Object**](object)

### Authorization

[conjurAuth](Home#conjurAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

