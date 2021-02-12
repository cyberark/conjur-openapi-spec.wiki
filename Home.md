# Documentation for Conjur

<a name="documentation-for-api-endpoints"></a>
## Documentation for API Endpoints

All URIs are relative to *http://localhost*

Class | Method | HTTP request | Description
------------ | ------------- | ------------- | -------------
*AuthnApi* | [**authenticate**](AuthnApi#authenticate) | **POST** /{authenticator}/{account}/{login}/authenticate | Gets a short-lived access token, which can be used to authenticate requests to (most of) the rest of the Conjur API.
*AuthnApi* | [**authenticateService**](AuthnApi#authenticateservice) | **POST** /{authenticator}/{service_id}/{account}/{login}/authenticate | Gets a short-lived access token, which can be used to authenticate requests to (most of) the rest of the Conjur API.
*AuthnApi* | [**gcpAuthenticate**](AuthnApi#gcpauthenticate) | **POST** /authn-gcp/{account}/authenticate | Authenticate with Conjur via Google Cloud Platform
*AuthnApi* | [**k8sInjectClientCert**](AuthnApi#k8sinjectclientcert) | **POST** /authn-k8s/{service_id}/inject_client_cert | Requests a client certificate injection into the desired K8s pod
*AuthnApi* | [**login**](AuthnApi#login) | **GET** /{authenticator}/{account}/login | Gets the API key of a user given the username and password via HTTP Basic Authentication.
*AuthnApi* | [**oidcAuthenticate**](AuthnApi#oidcauthenticate) | **POST** /authn-oidc/{service_id}/{account}/authenticate | Gets a short-lived access token, which can be used to authenticate requests to (most of) the rest of the Conjur API.
*AuthnApi* | [**rotateApiKey**](AuthnApi#rotateapikey) | **PUT** /{authenticator}/{account}/api_key | Rotates a user’s API key.
*AuthnApi* | [**serviceLogin**](AuthnApi#servicelogin) | **GET** /{authenticator}/{service_id}/{account}/login | Login with the given authenticator
*AuthnApi* | [**setPassword**](AuthnApi#setpassword) | **PUT** /authn/{account}/password | Changes a user’s password.
*AuthnApi* | [**updateAuthenticatorConfig**](AuthnApi#updateauthenticatorconfig) | **PATCH** /{authenticator}/{service_id}/{account} | Updates the authenticators configuration
*CertificateAuthorityApi* | [**sign**](CertificateAuthorityApi#sign) | **POST** /ca/{account}/{service_id}/sign | Gets a signed certificate from the configured Certificate Authority service.
*HostFactoryApi* | [**createHost**](HostFactoryApi#createhost) | **POST** /host_factories/hosts | Creates a Host using the Host Factory.
*HostFactoryApi* | [**createHostToken**](HostFactoryApi#createhosttoken) | **POST** /host_factory_tokens | Creates one or more host identity tokens.
*HostFactoryApi* | [**revokeHostToken**](HostFactoryApi#revokehosttoken) | **DELETE** /host_factory_tokens/{token} | Revokes a token, immediately disabling it.
*PoliciesApi* | [**loadPolicy**](PoliciesApi#loadpolicy) | **PUT** /policies/{account}/policy/{identifier} | Loads or replaces a Conjur policy document.
*PoliciesApi* | [**modifyPolicy**](PoliciesApi#modifypolicy) | **PATCH** /policies/{account}/policy/{identifier} | Modifies an existing Conjur policy.
*PoliciesApi* | [**updatePolicy**](PoliciesApi#updatepolicy) | **POST** /policies/{account}/policy/{identifier} | Adds data to the existing Conjur policy.
*PublicKeysApi* | [**showPublicKeys**](PublicKeysApi#showpublickeys) | **GET** /public_keys/{account}/{kind}/{identifier} | Shows all public keys for a resource.
*ResourcesApi* | [**getResource**](ResourcesApi#getresource) | **GET** /resources/{account}/{kind}/{identifier} | Shows a description of a single resource.
*ResourcesApi* | [**getResources**](ResourcesApi#getresources) | **GET** /resources | Lists resources within an organization account.
*ResourcesApi* | [**getResourcesOnAccount**](ResourcesApi#getresourcesonaccount) | **GET** /resources/{account} | Lists resources within an organization account.
*ResourcesApi* | [**getSimilarResourcesOnAccount**](ResourcesApi#getsimilarresourcesonaccount) | **GET** /resources/{account}/{kind} | Lists resources of the same kind within an organization account.
*RolesApi* | [**addMember**](RolesApi#addmember) | **POST** /roles/{account}/{kind}/{identifier} | Update or modify an existing role membership
*RolesApi* | [**deleteMember**](RolesApi#deletemember) | **DELETE** /roles/{account}/{kind}/{identifier} | Deletes an existing role membership
*RolesApi* | [**getRole**](RolesApi#getrole) | **GET** /roles/{account}/{kind}/{identifier} | Get role information
*SecretsApi* | [**createVariable**](SecretsApi#createvariable) | **POST** /secrets/{account}/{kind}/{identifier} | Creates a secret value within the specified variable.
*SecretsApi* | [**getVariable**](SecretsApi#getvariable) | **GET** /secrets/{account}/{kind}/{identifier} | Fetches the value of a secret from the specified Variable.
*SecretsApi* | [**getVariables**](SecretsApi#getvariables) | **GET** /secrets | Fetch multiple secrets
*StatusApi* | [**authenticatorServiceStatus**](StatusApi#authenticatorservicestatus) | **GET** /authn-{authenticator}/{service_id}/{account}/status | Details whether an authentication service has been configured properly
*StatusApi* | [**authenticatorStatus**](StatusApi#authenticatorstatus) | **GET** /authn-{authenticator}/{account}/status | Details whether an authentication service has been configured properly
*StatusApi* | [**authenticatorsIndex**](StatusApi#authenticatorsindex) | **GET** /authenticators | Details about which authenticators are on the Conjur Server
*StatusApi* | [**whoAmI**](StatusApi#whoami) | **GET** /whoami | Provides information about the client making an API request.


<a name="documentation-for-models"></a>
## Documentation for Models

 - [AuthenticatorStatus](./AuthenticatorStatus)
 - [Authenticators](./Authenticators)
 - [AuthenticatorsResponse](./AuthenticatorsResponse)
 - [CertificateJson](./CertificateJson)
 - [CreateHostRequest](./CreateHostRequest)
 - [CsrBody](./CsrBody)
 - [ExternalAuthenticators](./ExternalAuthenticators)
 - [HostFactoryTokenRequest](./HostFactoryTokenRequest)
 - [InlineObject](./InlineObject)
 - [InlineObject1](./InlineObject1)
 - [InlineObject2](./InlineObject2)
 - [WhoAmI](./WhoAmI)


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

