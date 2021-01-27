# HostFactoryApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**createHost**](HostFactoryApi.md#createHost) | **POST** /host_factories/hosts | Creates a Host using the Host Factory.
[**createHostToken**](HostFactoryApi.md#createHostToken) | **POST** /host_factory_tokens | Creates one or more host identity tokens.
[**revokeHostToken**](HostFactoryApi.md#revokeHostToken) | **DELETE** /host_factory_tokens/{token} | Revokes a token, immediately disabling it.


<a name="createHost"></a>
# **createHost**
> Object createHost(id, annotations)

Creates a Host using the Host Factory.

    Creates a Host using the Host Factory and returns a JSON description of it.  Requires a host factory token, which can be created using the create tokens API. In practice, this token is usually provided automatically as part of Conjur integration with your host provisioning infrastructure.  Note: If the token was created with a CIDR restriction, you must make this API request from a whitelisted address.

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**| Identifier of the host to be created. It will be created within the account of the host factory. | [default to null]
 **annotations** | [**Object**](..//Models/object.md)| Annotations to apply to the new host | [optional] [default to null]

### Return type

[**Object**](..//Models/object.md)

### Authorization

[conjurAuth](../README.md#conjurAuth)

### HTTP request headers

- **Content-Type**: application/x-www-form-urlencoded
- **Accept**: application/json

<a name="createHostToken"></a>
# **createHostToken**
> Object createHostToken(expiration, hostFactory, count, cidr)

Creates one or more host identity tokens.

    Creates one or more tokens which can be used to bootstrap host identity. Responds with a JSON document containing the tokens and their restrictions.  If the tokens are created with a CIDR restriction, Conjur will only accept them from the whitelisted IP ranges.  ##### Permissions required  &#x60;execute&#x60; privilege on the Host Factory.

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **expiration** | **String**| &#x60;ISO 8601 datetime&#x60; denoting a requested expiration time. | [default to null]
 **hostFactory** | **String**| Fully qualified host factory ID | [default to null]
 **count** | **Integer**| Number of host tokens to create | [optional] [default to null]
 **cidr** | [**List**](..//Models/String.md)| Number of host tokens to create | [optional] [default to null]

### Return type

[**Object**](..//Models/object.md)

### Authorization

[conjurAuth](../README.md#conjurAuth)

### HTTP request headers

- **Content-Type**: application/x-www-form-urlencoded
- **Accept**: application/json

<a name="revokeHostToken"></a>
# **revokeHostToken**
> revokeHostToken(token, body)

Revokes a token, immediately disabling it.

    Revokes a token, immediately disabling it.  ##### Permissions required  &#x60;update&#x60; privilege on the host factory.

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **token** | **String**| The host factory token to revoke | [default to null]
 **body** | **String**|  | [optional]

### Return type

null (empty response body)

### Authorization

[conjurAuth](../README.md#conjurAuth)

### HTTP request headers

- **Content-Type**: text/plain
- **Accept**: Not defined

