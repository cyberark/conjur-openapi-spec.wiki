# Documentation for Conjur

<a name="documentation-for-api-endpoints"></a>
## Documentation for API Endpoints

All URIs are relative to *http://localhost*

Class | Method | HTTP request | Description
------------ | ------------- | ------------- | -------------
*AuthenticationApi* | [**changePassword**](AuthenticationApi#changepassword) | **PUT** /authn/{account}/password | Changes a user’s password.
*AuthenticationApi* | [**enableAuthenticatorInstance**](AuthenticationApi#enableauthenticatorinstance) | **PATCH** /{authenticator}/{service_id}/{account} | Enables or disables authenticator service instances.
*AuthenticationApi* | [**getAPIKey**](AuthenticationApi#getapikey) | **GET** /authn/{account}/login | Gets the API key of a user given the username and password via HTTP Basic Authentication.
*AuthenticationApi* | [**getAPIKeyViaLDAP**](AuthenticationApi#getapikeyvialdap) | **GET** /authn-ldap/{service_id}/{account}/login | Gets the Conjur API key of a user given the LDAP username and password via HTTP Basic Authentication.
*AuthenticationApi* | [**getAccessToken**](AuthenticationApi#getaccesstoken) | **POST** /authn/{account}/{login}/authenticate | Gets a short-lived access token, which is required in the header of most subsequent API requests.
*AuthenticationApi* | [**getAccessTokenViaAWS**](AuthenticationApi#getaccesstokenviaaws) | **POST** /authn-iam/{service_id}/{account}/{login}/authenticate | Get a short-lived access token for applications running in AWS.
*AuthenticationApi* | [**getAccessTokenViaAzure**](AuthenticationApi#getaccesstokenviaazure) | **POST** /authn-azure/{service_id}/{account}/{login}/authenticate | Gets a short-lived access token for applications running in Azure.
*AuthenticationApi* | [**getAccessTokenViaGCP**](AuthenticationApi#getaccesstokenviagcp) | **POST** /authn-gcp/{account}/authenticate | Gets a short-lived access token for applications running in Google Cloud Platform.
*AuthenticationApi* | [**getAccessTokenViaKubernetes**](AuthenticationApi#getaccesstokenviakubernetes) | **POST** /authn-k8s/{service_id}/{account}/{login}/authenticate | Gets a short-lived access token for applications running in Kubernetes.
*AuthenticationApi* | [**getAccessTokenViaLDAP**](AuthenticationApi#getaccesstokenvialdap) | **POST** /authn-ldap/{service_id}/{account}/{login}/authenticate | Gets a short-lived access token for users and hosts using their LDAP identity to access the Conjur API.
*AuthenticationApi* | [**getAccessTokenViaOIDC**](AuthenticationApi#getaccesstokenviaoidc) | **POST** /authn-oidc/{service_id}/{account}/authenticate | Gets a short-lived access token for applications using OpenID Connect (OIDC) to access the Conjur API.
*AuthenticationApi* | [**k8sInjectClientCert**](AuthenticationApi#k8sinjectclientcert) | **POST** /authn-k8s/{service_id}/inject_client_cert | For applications running in Kubernetes; sends Conjur a certificate signing request (CSR) and requests a client certificate injected into the application's Kubernetes pod.
*AuthenticationApi* | [**rotateApiKey**](AuthenticationApi#rotateapikey) | **PUT** /authn/{account}/api_key | Rotates a role's API key.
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
 - [AuthenticatorsResponse](./AuthenticatorsResponse)
 - [AzureIdentityToken](./AzureIdentityToken)
 - [CertificateJson](./CertificateJson)
 - [CreateHostRequest](./CreateHostRequest)
 - [CsrBody](./CsrBody)
 - [GoogleIdentityToken](./GoogleIdentityToken)
 - [HostFactoryTokenRequest](./HostFactoryTokenRequest)
 - [InlineObject](./InlineObject)
 - [OIDCToken](./OIDCToken)
 - [ServiceAuthenticators](./ServiceAuthenticators)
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

<a name="conjurKubernetesMutualTls"></a>
### conjurKubernetesMutualTls

- **Type**: HTTP basic authentication

