# AuthnApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**authenticate**](AuthnApi.md#authenticate) | **POST** /{authenticator}/{account}/{login}/authenticate | Gets a short-lived access token, which can be used to authenticate requests to (most of) the rest of the Conjur API.
[**authenticateService**](AuthnApi.md#authenticateService) | **POST** /{authenticator}/{service_id}/{account}/{login}/authenticate | Gets a short-lived access token, which can be used to authenticate requests to (most of) the rest of the Conjur API.
[**login**](AuthnApi.md#login) | **GET** /{authenticator}/{account}/login | Gets the API key of a user given the username and password via HTTP Basic Authentication.
[**rotateApiKey**](AuthnApi.md#rotateApiKey) | **PUT** /{authenticator}/{account}/api_key | Rotates a user’s API key.
[**serviceLogin**](AuthnApi.md#serviceLogin) | **GET** /{authenticator}/{service_id}/{account}/login | Login with the given authenticator
[**setPassword**](AuthnApi.md#setPassword) | **PUT** /authn/{account}/password | Changes a user’s password.
[**updateAuthenticatorConfig**](AuthnApi.md#updateAuthenticatorConfig) | **PATCH** /{authenticator}/{service_id}/{account} | Updates the authenticators configuration


<a name="authenticate"></a>
# **authenticate**
> String authenticate(authenticator, account, login, body, acceptEncoding)

Gets a short-lived access token, which can be used to authenticate requests to (most of) the rest of the Conjur API.

    A client can obtain an access token by presenting a valid login name and API key. The login must be URL encoded. For example, &#x60;alice@devops&#x60; must be encoded as &#x60;alice%40devops&#x60;.  For host authentication, the login is the host ID with the prefix &#x60;host/&#x60;. For example, the host webserver would login as &#x60;host/webserver&#x60;, and would be encoded as &#x60;host%2Fwebserver&#x60;.  For API usage, the access token is ordinarily passed as an HTTP Authorization &#x60;Token&#x60; header.

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **authenticator** | **String**| The authenticator | [default to null] [enum: authn, authn-iam, authn-ldap, authn-k8s, authn-azure]
 **account** | **String**| Organization account name | [default to null]
 **login** | **String**| Login name of the client. For users, it’s the user id. For hosts, the login name is &#x60;host/&lt;host-id&gt;&#x60; | [default to null]
 **body** | **String**| API Key |
 **acceptEncoding** | **String**| Setting the Accept-Encoding header to base64 will return a pre-encoded access token | [optional] [default to null]

### Return type

[**String**](..//Models/string.md)

### Authorization

[conjurAuth](../README.md#conjurAuth)

### HTTP request headers

- **Content-Type**: text/plain
- **Accept**: text/plain

<a name="authenticateService"></a>
# **authenticateService**
> String authenticateService(authenticator, serviceId, account, login, body, acceptEncoding)

Gets a short-lived access token, which can be used to authenticate requests to (most of) the rest of the Conjur API.

    A client can obtain an access token by presenting a valid login name and API key. The login must be URL encoded. For example, &#x60;alice@devops&#x60; must be encoded as &#x60;alice%40devops&#x60;. For host authentication, the login is the host ID with the prefix &#x60;host/&#x60;. For example, the host webserver would login as &#x60;host/webserver&#x60;, and would be encoded as &#x60;host%2Fwebserver&#x60;. For API usage, the access token is ordinarily passed as an HTTP Authorization &#x60;Token&#x60; header.

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **authenticator** | **String**| The authenticator | [default to null] [enum: authn-iam, authn-ldap, authn-k8s, authn-azure]
 **serviceId** | **String**| The authenticator service | [default to null]
 **account** | **String**| Organization account name | [default to null]
 **login** | **String**| Login name of the client. For users, it’s the user id. For hosts, the login name is &#x60;host/&lt;host-id&gt;&#x60; | [default to null]
 **body** | **String**| API Key |
 **acceptEncoding** | **String**| Setting the Accept-Encoding header to base64 will return a pre-encoded access token | [optional] [default to null]

### Return type

[**String**](..//Models/string.md)

### Authorization

[conjurAuth](../README.md#conjurAuth)

### HTTP request headers

- **Content-Type**: text/plain
- **Accept**: text/plain

<a name="login"></a>
# **login**
> String login(authenticator, account)

Gets the API key of a user given the username and password via HTTP Basic Authentication.

    Passwords are stored in the Conjur database using &#x60;bcrypt&#x60; with a work factor of 12. Therefore, login is a fairly expensive operation. However, once the API key is obtained, it may be used to inexpensively obtain access tokens by calling the Authenticate method. An access token is required to use most other parts of the Conjur API.  Your HTTP/REST client probably provides HTTP basic authentication support. For example, curl and all of the Conjur client libraries provide this.  Note that machine roles (Hosts) do not have passwords and do not need to login.

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **authenticator** | [**Authenticators**](..//Models/.md)| The Authenticator | [default to null] [enum: authn, authn-iam, authn-oidc, authn-ldap, authn-k8s, authn-gcp, authn-azure]
 **account** | **String**| Organization account name | [default to null]

### Return type

[**String**](..//Models/string.md)

### Authorization

[basicAuth](../README.md#basicAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain

<a name="rotateApiKey"></a>
# **rotateApiKey**
> String rotateApiKey(authenticator, account, role)

Rotates a user’s API key.

    Any role can rotate its own API key. The name and password or current API key of the role must be provided via HTTP Basic Authorization. Your HTTP/REST client probably provides HTTP basic authentication support. For example, curl and all of the Conjur client libraries provide this. Note that the body of the request must be the empty string.

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **authenticator** | [**Authenticators**](..//Models/.md)| The authenticator | [default to null] [enum: authn, authn-iam, authn-oidc, authn-ldap, authn-k8s, authn-gcp, authn-azure]
 **account** | **String**| Organization account name | [default to null]
 **role** | **String**| (**Optional**) role specifier in &#x60;{kind}:{identifier}&#x60; format ##### Permissions required &#x60;update&#x60; privilege on the role whose API key is being rotated. | [optional] [default to null]

### Return type

[**String**](..//Models/string.md)

### Authorization

[basicAuth](../README.md#basicAuth), [conjurAuth](../README.md#conjurAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain

<a name="serviceLogin"></a>
# **serviceLogin**
> String serviceLogin(authenticator, serviceId, account)

Login with the given authenticator

    Passwords are stored in the Conjur database using &#x60;bcrypt&#x60; with a work factor of 12. Therefore, login is a fairly expensive operation. However, once the API key is obtained, it may be used to inexpensively obtain access tokens by calling the Authenticate method. An access token is required to use most other parts of the Conjur API. Your HTTP/REST client probably provides HTTP basic authentication support. For example, curl and all of the Conjur client libraries provide this. Note that machine roles (Hosts) do not have passwords and do not need to login.

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **authenticator** | [**ExternalAuthenticators**](..//Models/.md)| The authenticator to login with | [default to null] [enum: authn-iam, authn-oidc, authn-ldap, authn-k8s, authn-gcp, authn-azure]
 **serviceId** | **String**| The service id of the authenticator | [default to null]
 **account** | **String**| Organization account name | [default to null]

### Return type

[**String**](..//Models/string.md)

### Authorization

[basicAuth](../README.md#basicAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: text/plain

<a name="setPassword"></a>
# **setPassword**
> setPassword(account, body)

Changes a user’s password.

    You must provide the login name and current password or API key of the user whose password is to be updated in an HTTP Basic Authentication header. Also replaces the user’s API key with a new securely generated random value. You can fetch the new API key by using Login.  Your HTTP/REST client probably provides HTTP basic authentication support. For example, curl and all of the Conjur client libraries provide this.  Note that machine roles (Hosts) do not have passwords. They authenticate using their API keys, while passwords are only used by human users.

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account** | **String**| Organization account name | [default to null]
 **body** | **String**| New password |

### Return type

null (empty response body)

### Authorization

[basicAuth](../README.md#basicAuth)

### HTTP request headers

- **Content-Type**: text/plain
- **Accept**: Not defined

<a name="updateAuthenticatorConfig"></a>
# **updateAuthenticatorConfig**
> updateAuthenticatorConfig(authenticator, serviceId, account, enabled)

Updates the authenticators configuration

    Allows you to either enable or disable a given authenticator &gt; This endpoint is part of an early implementation of support for enabling Conjur &gt; authenticators via the API, and is currently available at the Community (or early alpha) level. &gt; This endpoint is still subject to breaking changes in the future. 

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **authenticator** | [**ExternalAuthenticators**](..//Models/.md)| The authenticator to update | [default to null] [enum: authn-iam, authn-oidc, authn-ldap, authn-k8s, authn-gcp, authn-azure]
 **serviceId** | **String**| The service id of the authenticator | [default to null]
 **account** | **String**| Organization account name | [default to null]
 **enabled** | **Boolean**|  | [optional] [default to null]

### Return type

null (empty response body)

### Authorization

[conjurAuth](../README.md#conjurAuth)

### HTTP request headers

- **Content-Type**: application/x-www-form-urlencoded
- **Accept**: Not defined

