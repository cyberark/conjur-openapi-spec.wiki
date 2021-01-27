# Documentation for Conjur

<a name="documentation-for-api-endpoints"></a>
## Documentation for API Endpoints

All URIs are relative to *http://localhost*

Class | Method | HTTP request | Description
------------ | ------------- | ------------- | -------------
*AuthnApi* | [**authenticate**](Apis/AuthnApi.md#authenticate) | **POST** /{authenticator}/{account}/{login}/authenticate | Gets a short-lived access token, which can be used to authenticate requests to (most of) the rest of the Conjur API.
*AuthnApi* | [**authenticateService**](Apis/AuthnApi.md#authenticateservice) | **POST** /{authenticator}/{service_id}/{account}/{login}/authenticate | Gets a short-lived access token, which can be used to authenticate requests to (most of) the rest of the Conjur API.
*AuthnApi* | [**login**](Apis/AuthnApi.md#login) | **GET** /{authenticator}/{account}/login | Gets the API key of a user given the username and password via HTTP Basic Authentication.
*AuthnApi* | [**rotateApiKey**](Apis/AuthnApi.md#rotateapikey) | **PUT** /{authenticator}/{account}/api_key | Rotates a user’s API key.
*AuthnApi* | [**serviceLogin**](Apis/AuthnApi.md#servicelogin) | **GET** /{authenticator}/{service_id}/{account}/login | Login with the given authenticator
*AuthnApi* | [**setPassword**](Apis/AuthnApi.md#setpassword) | **PUT** /authn/{account}/password | Changes a user’s password.
*AuthnApi* | [**updateAuthenticatorConfig**](Apis/AuthnApi.md#updateauthenticatorconfig) | **PATCH** /{authenticator}/{service_id}/{account} | Updates the authenticators configuration
*CertificateAuthorityApi* | [**sign**](Apis/CertificateAuthorityApi.md#sign) | **POST** /ca/{account}/{service_id}/sign | Gets a signed certificate from the configured Certificate Authority service.
*HostFactoryApi* | [**createHost**](Apis/HostFactoryApi.md#createhost) | **POST** /host_factories/hosts | Creates a Host using the Host Factory.
*HostFactoryApi* | [**createHostToken**](Apis/HostFactoryApi.md#createhosttoken) | **POST** /host_factory_tokens | Creates one or more host identity tokens.
*HostFactoryApi* | [**revokeHostToken**](Apis/HostFactoryApi.md#revokehosttoken) | **DELETE** /host_factory_tokens/{token} | Revokes a token, immediately disabling it.
*PoliciesApi* | [**loadPolicy**](Apis/PoliciesApi.md#loadpolicy) | **PUT** /policies/{account}/policy/{identifier} | Loads or replaces a Conjur policy document.
*PoliciesApi* | [**modifyPolicy**](Apis/PoliciesApi.md#modifypolicy) | **PATCH** /policies/{account}/policy/{identifier} | Modifies an existing Conjur policy.
*PoliciesApi* | [**updatePolicy**](Apis/PoliciesApi.md#updatepolicy) | **POST** /policies/{account}/policy/{identifier} | Adds data to the existing Conjur policy.
*PublicKeysApi* | [**showPublicKeys**](Apis/PublicKeysApi.md#showpublickeys) | **GET** /public_keys/{account}/{kind}/{identifier} | Shows all public keys for a resource.
*ResourcesApi* | [**getResource**](Apis/ResourcesApi.md#getresource) | **GET** /resources/{account}/{kind}/{identifier} | Shows a description of a single resource.
*ResourcesApi* | [**getResources**](Apis/ResourcesApi.md#getresources) | **GET** /resources | Lists resources within an organization account.
*ResourcesApi* | [**getResourcesOnAccount**](Apis/ResourcesApi.md#getresourcesonaccount) | **GET** /resources/{account} | Lists resources within an organization account.
*ResourcesApi* | [**getSimilarResourcesOnAccount**](Apis/ResourcesApi.md#getsimilarresourcesonaccount) | **GET** /resources/{account}/{kind} | Lists resources of the same kind within an organization account.
*RolesApi* | [**addMember**](Apis/RolesApi.md#addmember) | **POST** /roles/{account}/{kind}/{identifier} | Update or modify an existing role membership
*RolesApi* | [**deleteMember**](Apis/RolesApi.md#deletemember) | **DELETE** /roles/{account}/{kind}/{identifier} | Deletes an existing role membership
*RolesApi* | [**getRole**](Apis/RolesApi.md#getrole) | **GET** /roles/{account}/{kind}/{identifier} | Get role information
*SecretsApi* | [**createVariable**](Apis/SecretsApi.md#createvariable) | **POST** /secrets/{account}/{kind}/{identifier} | Creates a secret value within the specified variable.
*SecretsApi* | [**getVariable**](Apis/SecretsApi.md#getvariable) | **GET** /secrets/{account}/{kind}/{identifier} | Fetches the value of a secret from the specified Variable.
*SecretsApi* | [**getVariables**](Apis/SecretsApi.md#getvariables) | **GET** /secrets | Fetch multiple secrets
*StatusApi* | [**authenticatorServiceStatus**](Apis/StatusApi.md#authenticatorservicestatus) | **GET** /authn-{authenticator}/{service_id}/{account}/status | Details whether an authentication service has been configured properly
*StatusApi* | [**authenticatorStatus**](Apis/StatusApi.md#authenticatorstatus) | **GET** /authn-{authenticator}/{account}/status | Details whether an authentication service has been configured properly
*StatusApi* | [**authenticatorsIndex**](Apis/StatusApi.md#authenticatorsindex) | **GET** /authenticators | Details about which authenticators are on the Conjur Server
*StatusApi* | [**whoAmI**](Apis/StatusApi.md#whoami) | **GET** /whoami | Provides information about the client making an API request.


<a name="documentation-for-models"></a>
## Documentation for Models

 - [AuthenticatorStatus](.//Models/AuthenticatorStatus.md)
 - [Authenticators](.//Models/Authenticators.md)
 - [AuthenticatorsResponse](.//Models/AuthenticatorsResponse.md)
 - [CertificateJson](.//Models/CertificateJson.md)
 - [CreateHostRequest](.//Models/CreateHostRequest.md)
 - [CsrBody](.//Models/CsrBody.md)
 - [ExternalAuthenticators](.//Models/ExternalAuthenticators.md)
 - [HostFactoryTokenRequest](.//Models/HostFactoryTokenRequest.md)
 - [InlineObject](.//Models/InlineObject.md)
 - [WhoAmI](.//Models/WhoAmI.md)


<a name="documentation-for-authorization"></a>
## Documentation for Authorization

<a name="basicAuth"></a>
### basicAuth

- **Type**: HTTP basic authentication

<a name="conjurAuth"></a>
### conjurAuth

- **Type**: API key
- **API key parameter name**: Authorization
- **Location**: HTTP header

