# PoliciesApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**loadPolicy**](PoliciesApi.md#loadPolicy) | **PUT** /policies/{account}/policy/{identifier} | Loads or replaces a Conjur policy document.
[**modifyPolicy**](PoliciesApi.md#modifyPolicy) | **PATCH** /policies/{account}/policy/{identifier} | Modifies an existing Conjur policy.
[**updatePolicy**](PoliciesApi.md#updatePolicy) | **POST** /policies/{account}/policy/{identifier} | Adds data to the existing Conjur policy.


<a name="loadPolicy"></a>
# **loadPolicy**
> Object loadPolicy(account, identifier, body)

Loads or replaces a Conjur policy document.

    Loads or replaces a Conjur policy document.  **Any policy data which already exists on the server but is not explicitly specified in the new policy file will be deleted!**.

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account** | **String**| Organization account name | [default to null]
 **identifier** | **String**| ID of the policy to load (root if no root policy has been loaded yet) | [default to null]
 **body** | **String**| Policy |

### Return type

[**Object**](..//Models/object.md)

### Authorization

[conjurAuth](../README.md#conjurAuth)

### HTTP request headers

- **Content-Type**: text/yaml, text/x-yaml, application/x-yaml, text/plain
- **Accept**: application/json

<a name="modifyPolicy"></a>
# **modifyPolicy**
> Object modifyPolicy(account, identifier, body)

Modifies an existing Conjur policy.

    Modifies an existing Conjur policy. Data may be explicitly deleted using the &#x60;!delete&#x60;, &#x60;!revoke&#x60;, and &#x60;!deny&#x60; statements. Unlike &#x60;replace&#x60; mode, no data is ever implicitly deleted.  ##### Permissions required &#x60;create&#x60; privilege on the policy.

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account** | **String**| Organization account name | [default to null]
 **identifier** | **String**| ID of the policy to update | [default to null]
 **body** | **String**| Policy |

### Return type

[**Object**](..//Models/object.md)

### Authorization

[conjurAuth](../README.md#conjurAuth)

### HTTP request headers

- **Content-Type**: text/yaml, text/x-yaml, application/x-yaml, text/plain
- **Accept**: application/json

<a name="updatePolicy"></a>
# **updatePolicy**
> Object updatePolicy(account, identifier, body)

Adds data to the existing Conjur policy.

    Adds data to the existing Conjur policy. Deletions are not allowed. Any policy objects that exist on the server but are omitted from the policy file will not be deleted and any explicit deletions in the policy file will result in an error. ##### Permissions required &#x60;create&#x60; privilege on the policy.

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account** | **String**| Organization account name | [default to null]
 **identifier** | **String**| ID of the policy to update | [default to null]
 **body** | **String**| Policy |

### Return type

[**Object**](..//Models/object.md)

### Authorization

[conjurAuth](../README.md#conjurAuth)

### HTTP request headers

- **Content-Type**: text/yaml, text/x-yaml, application/x-yaml, text/plain
- **Accept**: application/json

