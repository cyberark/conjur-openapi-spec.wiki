# PoliciesApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**loadPolicy**](PoliciesApi#loadPolicy) | **POST** /policies/{account}/policy/{identifier} | Adds data to the existing Conjur policy.
[**replacePolicy**](PoliciesApi#replacePolicy) | **PUT** /policies/{account}/policy/{identifier} | Loads or replaces a Conjur policy document.
[**updatePolicy**](PoliciesApi#updatePolicy) | **PATCH** /policies/{account}/policy/{identifier} | Modifies an existing Conjur policy.


<a name="loadPolicy"></a>
# **loadPolicy**
> replacePolicy_201_response loadPolicy(accountidentifierbodyX-Request-Id)

Adds data to the existing Conjur policy.

Adds data to the existing Conjur policy. Deletions are not allowed. Any policy objects that exist on the server but are omitted from the policy file will not be deleted and any explicit deletions in the policy file will result in an error.  ##### Permissions required  `create` privilege on the policy.\" 

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account** | **String**| Organization account name | [default to null]
 **identifier** | **String**| ID of the policy to update | [default to null]
 **body** | **String**| Policy |
 **X-Request-Id** | **String**| Add an ID to the request being made so it can be tracked in Conjur. If not provided the server will automatically generate one.  | [optional] [default to null]

### Return type

[**replacePolicy_201_response**](replacePolicy_201_response)

### Authorization

[conjurAuth](Home#conjurAuth)

### HTTP request headers

- **Content-Type**: application/x-yamltext/plaintext/x-yamltext/yaml
- **Accept**: application/json

<a name="replacePolicy"></a>
# **replacePolicy**
> replacePolicy_201_response replacePolicy(accountidentifierbodyX-Request-Id)

Loads or replaces a Conjur policy document.

Loads or replaces a Conjur policy document.  **Any policy data which already exists on the server but is not explicitly specified in the new policy file will be deleted!**. 

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account** | **String**| Organization account name | [default to null]
 **identifier** | **String**| ID of the policy to load (root if no root policy has been loaded yet) | [default to null]
 **body** | **String**| Policy |
 **X-Request-Id** | **String**| Add an ID to the request being made so it can be tracked in Conjur. If not provided the server will automatically generate one.  | [optional] [default to null]

### Return type

[**replacePolicy_201_response**](replacePolicy_201_response)

### Authorization

[conjurAuth](Home#conjurAuth)

### HTTP request headers

- **Content-Type**: application/x-yamltext/plaintext/x-yamltext/yaml
- **Accept**: application/json

<a name="updatePolicy"></a>
# **updatePolicy**
> replacePolicy_201_response updatePolicy(accountidentifierbodyX-Request-Id)

Modifies an existing Conjur policy.

Modifies an existing Conjur policy. Data may be explicitly deleted using the `!delete`, `!revoke`, and `!deny` statements. Unlike `replace` mode, no data is ever implicitly deleted.  ##### Permissions required 

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account** | **String**| Organization account name | [default to null]
 **identifier** | **String**| ID of the policy to update | [default to null]
 **body** | **String**| Policy |
 **X-Request-Id** | **String**| Add an ID to the request being made so it can be tracked in Conjur. If not provided the server will automatically generate one.  | [optional] [default to null]

### Return type

[**replacePolicy_201_response**](replacePolicy_201_response)

### Authorization

[conjurAuth](Home#conjurAuth)

### HTTP request headers

- **Content-Type**: application/x-yamltext/plaintext/x-yamltext/yaml
- **Accept**: application/json

