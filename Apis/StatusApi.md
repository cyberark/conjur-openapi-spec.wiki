# StatusApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**getAuthenticators**](StatusApi#getAuthenticators) | **GET** /authenticators | Details about which authenticators are on the Conjur Server
[**getGCPAuthenticatorStatus**](StatusApi#getGCPAuthenticatorStatus) | **GET** /authn-gcp/{account}/status | Details whether an authentication service has been configured properly
[**getServiceAuthenticatorStatus**](StatusApi#getServiceAuthenticatorStatus) | **GET** /{authenticator}/{service_id}/{account}/status | Details whether an authentication service has been configured properly
[**whoAmI**](StatusApi#whoAmI) | **GET** /whoami | Provides information about the client making an API request.


<a name="getAuthenticators"></a>
# **getAuthenticators**
> getAuthenticators_200_response getAuthenticators(X-Request-Id)

Details about which authenticators are on the Conjur Server

Response contains three members: installed, configured, and enabled.  installed: The authenticator is implemented in Conjur and is available for configuration configured: The authenticator has a webservice in the DB that was loaded by policy enabled: The authenticator is enabled (in the DB or in the ENV) and is ready for authentication 

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **X-Request-Id** | **String**| Add an ID to the request being made so it can be tracked in Conjur. If not provided the server will automatically generate one.  | [optional] [default to null]

### Return type

[**getAuthenticators_200_response**](getAuthenticators_200_response)

### Authorization

[basicAuth](Home#basicAuth), [conjurKubernetesMutualTls](Home#conjurKubernetesMutualTls), [conjurAuth](Home#conjurAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

<a name="getGCPAuthenticatorStatus"></a>
# **getGCPAuthenticatorStatus**
> getGCPAuthenticatorStatus_200_response getGCPAuthenticatorStatus(accountX-Request-Id)

Details whether an authentication service has been configured properly

Once the status webservice has been properly configured and the relevant user groups have been given permissions to access the status webservice, the users in those groups can check the status of the authenticator.  This operation only supports the GCP authenticator  See [Conjur Documentation](https://docs.conjur.org/Latest/en/Content/Integrations/Authn-status.htm) for details on setting up the authenticator status webservice. 

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account** | **String**| The organization account name | [default to null]
 **X-Request-Id** | **String**| Add an ID to the request being made so it can be tracked in Conjur. If not provided the server will automatically generate one.  | [optional] [default to null]

### Return type

[**getGCPAuthenticatorStatus_200_response**](getGCPAuthenticatorStatus_200_response)

### Authorization

[conjurAuth](Home#conjurAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/jsontext/html

<a name="getServiceAuthenticatorStatus"></a>
# **getServiceAuthenticatorStatus**
> getGCPAuthenticatorStatus_200_response getServiceAuthenticatorStatus(authenticatorservice\_idaccountX-Request-Id)

Details whether an authentication service has been configured properly

Once the status webservice has been properly configured and the relevant user groups have been given permissions to access the status webservice, the users in those groups can check the status of the authenticator.  Supported Authenticators:   - Azure   - OIDC  Not Supported:   - AWS IAM   - Kubernetes   - LDAP  See [Conjur Documentation](https://docs.conjur.org/Latest/en/Content/Integrations/Authn-status.htm) for details on setting up the authenticator status webservice. 

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **authenticator** | **String**| The type of authenticator | [default to null]
 **service\_id** | **String**| URL-Encoded authenticator service ID | [default to null]
 **account** | **String**| The organization account name | [default to null]
 **X-Request-Id** | **String**| Add an ID to the request being made so it can be tracked in Conjur. If not provided the server will automatically generate one.  | [optional] [default to null]

### Return type

[**getGCPAuthenticatorStatus_200_response**](getGCPAuthenticatorStatus_200_response)

### Authorization

[conjurAuth](Home#conjurAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/jsontext/html

<a name="whoAmI"></a>
# **whoAmI**
> whoAmI_200_response whoAmI(X-Request-Id)

Provides information about the client making an API request.

WhoAmI provides information about the client making an API request. It can be used to help troubleshoot configuration by verifying authentication and the client IP address for audit and network access restrictions. For more information, see Host Attributes. 

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **X-Request-Id** | **String**| Add an ID to the request being made so it can be tracked in Conjur. If not provided the server will automatically generate one.  | [optional] [default to null]

### Return type

[**whoAmI_200_response**](whoAmI_200_response)

### Authorization

[conjurAuth](Home#conjurAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

