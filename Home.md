# Documentation for Conjur

<a name="documentation-for-api-endpoints"></a>
## Documentation for API Endpoints

All URIs are relative to *http://localhost*

Class | Method | HTTP request | Description
------------ | ------------- | ------------- | -------------
*AuthenticationApi* | [**changePassword**](AuthenticationApi#changepassword) | **PUT** /authn/{account}/password | Changes a user’s password.
*AuthenticationApi* | [**enableAuthenticator**](AuthenticationApi#enableauthenticator) | **PATCH** /{authenticator}/{account} | Enables or disables authenticator defined without service_id.
*AuthenticationApi* | [**enableAuthenticatorInstance**](AuthenticationApi#enableauthenticatorinstance) | **PATCH** /{authenticator}/{service_id}/{account} | Enables or disables authenticator service instances.
*AuthenticationApi* | [**getAPIKey**](AuthenticationApi#getapikey) | **GET** /authn/{account}/login | Gets the API key of a user given the username and password via HTTP Basic Authentication. 
*AuthenticationApi* | [**getAPIKeyViaLDAP**](AuthenticationApi#getapikeyvialdap) | **GET** /authn-ldap/{service_id}/{account}/login | Gets the Conjur API key of a user given the LDAP username and password via HTTP Basic Authentication. 
*AuthenticationApi* | [**getAccessToken**](AuthenticationApi#getaccesstoken) | **POST** /authn/{account}/{login}/authenticate | Gets a short-lived access token, which is required in the header of most subsequent API requests. 
*AuthenticationApi* | [**getAccessTokenViaAWS**](AuthenticationApi#getaccesstokenviaaws) | **POST** /authn-iam/{service_id}/{account}/{login}/authenticate | Get a short-lived access token for applications running in AWS.
*AuthenticationApi* | [**getAccessTokenViaAzure**](AuthenticationApi#getaccesstokenviaazure) | **POST** /authn-azure/{service_id}/{account}/{login}/authenticate | Gets a short-lived access token for applications running in Azure.
*AuthenticationApi* | [**getAccessTokenViaGCP**](AuthenticationApi#getaccesstokenviagcp) | **POST** /authn-gcp/{account}/authenticate | Gets a short-lived access token for applications running in Google Cloud Platform. 
*AuthenticationApi* | [**getAccessTokenViaJWT**](AuthenticationApi#getaccesstokenviajwt) | **POST** /authn-jwt/{service_id}/{account}/authenticate | Gets a short-lived access token for applications using JSON Web Token (JWT) to access the Conjur API. 
*AuthenticationApi* | [**getAccessTokenViaJWTWithId**](AuthenticationApi#getaccesstokenviajwtwithid) | **POST** /authn-jwt/{service_id}/{account}/{id}/authenticate | Gets a short-lived access token for applications using JSON Web Token (JWT) to access the Conjur API. Covers the case of use of optional URL parameter \"ID\" 
*AuthenticationApi* | [**getAccessTokenViaKubernetes**](AuthenticationApi#getaccesstokenviakubernetes) | **POST** /authn-k8s/{service_id}/{account}/{login}/authenticate | Gets a short-lived access token for applications running in Kubernetes.
*AuthenticationApi* | [**getAccessTokenViaLDAP**](AuthenticationApi#getaccesstokenvialdap) | **POST** /authn-ldap/{service_id}/{account}/{login}/authenticate | Gets a short-lived access token for users and hosts using their LDAP identity to access the Conjur API. 
*AuthenticationApi* | [**getAccessTokenViaOIDC**](AuthenticationApi#getaccesstokenviaoidc) | **POST** /authn-oidc/{service_id}/{account}/authenticate | Gets a short-lived access token for applications using OpenID Connect (OIDC) to access the Conjur API. 
*AuthenticationApi* | [**k8sInjectClientCert**](AuthenticationApi#k8sinjectclientcert) | **POST** /authn-k8s/{service_id}/inject_client_cert | For applications running in Kubernetes; sends Conjur a certificate signing request (CSR) and requests a client certificate injected into the application's Kubernetes pod. 
*AuthenticationApi* | [**rotateApiKey**](AuthenticationApi#rotateapikey) | **PUT** /authn/{account}/api_key | Rotates a role's API key.
*CertificateAuthorityApi* | [**sign**](CertificateAuthorityApi#sign) | **POST** /ca/{account}/{service_id}/sign | Gets a signed certificate from the configured Certificate Authority service.
*HostFactoryApi* | [**createHost**](HostFactoryApi#createhost) | **POST** /host_factories/hosts | Creates a Host using the Host Factory.
*HostFactoryApi* | [**createToken**](HostFactoryApi#createtoken) | **POST** /host_factory_tokens | Creates one or more host identity tokens.
*HostFactoryApi* | [**revokeToken**](HostFactoryApi#revoketoken) | **DELETE** /host_factory_tokens/{token} | Revokes a token, immediately disabling it.
*PoliciesApi* | [**loadPolicy**](PoliciesApi#loadpolicy) | **POST** /policies/{account}/policy/{identifier} | Adds data to the existing Conjur policy.
*PoliciesApi* | [**replacePolicy**](PoliciesApi#replacepolicy) | **PUT** /policies/{account}/policy/{identifier} | Loads or replaces a Conjur policy document.
*PoliciesApi* | [**updatePolicy**](PoliciesApi#updatepolicy) | **PATCH** /policies/{account}/policy/{identifier} | Modifies an existing Conjur policy.
*PublicKeysApi* | [**showPublicKeys**](PublicKeysApi#showpublickeys) | **GET** /public_keys/{account}/{kind}/{identifier} | Shows all public keys for a resource.
*ResourcesApi* | [**showResource**](ResourcesApi#showresource) | **GET** /resources/{account}/{kind}/{identifier} | Shows a description of a single resource.
*ResourcesApi* | [**showResourcesForAccount**](ResourcesApi#showresourcesforaccount) | **GET** /resources/{account} | Lists resources within an organization account.
*ResourcesApi* | [**showResourcesForAllAccounts**](ResourcesApi#showresourcesforallaccounts) | **GET** /resources | Lists resources within an organization account.
*ResourcesApi* | [**showResourcesForKind**](ResourcesApi#showresourcesforkind) | **GET** /resources/{account}/{kind} | Lists resources of the same kind within an organization account.
*RolesApi* | [**addMemberToRole**](RolesApi#addmembertorole) | **POST** /roles/{account}/{kind}/{identifier} | Update or modify an existing role membership
*RolesApi* | [**removeMemberFromRole**](RolesApi#removememberfromrole) | **DELETE** /roles/{account}/{kind}/{identifier} | Deletes an existing role membership
*RolesApi* | [**showRole**](RolesApi#showrole) | **GET** /roles/{account}/{kind}/{identifier} | Get role information
*SecretsApi* | [**createSecret**](SecretsApi#createsecret) | **POST** /secrets/{account}/{kind}/{identifier} | Creates a secret value within the specified variable.
*SecretsApi* | [**getSecret**](SecretsApi#getsecret) | **GET** /secrets/{account}/{kind}/{identifier} | Fetches the value of a secret from the specified Secret.
*SecretsApi* | [**getSecrets**](SecretsApi#getsecrets) | **GET** /secrets | Fetch multiple secrets
*StatusApi* | [**getAuthenticators**](StatusApi#getauthenticators) | **GET** /authenticators | Details about which authenticators are on the Conjur Server
*StatusApi* | [**getGCPAuthenticatorStatus**](StatusApi#getgcpauthenticatorstatus) | **GET** /authn-gcp/{account}/status | Details whether an authentication service has been configured properly
*StatusApi* | [**getServiceAuthenticatorStatus**](StatusApi#getserviceauthenticatorstatus) | **GET** /{authenticator}/{service_id}/{account}/status | Details whether an authentication service has been configured properly
*StatusApi* | [**whoAmI**](StatusApi#whoami) | **GET** /whoami | Provides information about the client making an API request.


<a name="documentation-for-models"></a>
## Documentation for Models

 - [Kind](./Kind)
 - [createHost_201_response](./createHost_201_response)
 - [createToken_200_response_inner](./createToken_200_response_inner)
 - [getAuthenticators_200_response](./getAuthenticators_200_response)
 - [getGCPAuthenticatorStatus_200_response](./getGCPAuthenticatorStatus_200_response)
 - [replacePolicy_201_response](./replacePolicy_201_response)
 - [showResourcesForAllAccounts_200_response](./showResourcesForAllAccounts_200_response)
 - [showResourcesForAllAccounts_200_response_oneOf_inner](./showResourcesForAllAccounts_200_response_oneOf_inner)
 - [showResourcesForAllAccounts_200_response_oneOf_inner_annotations_inner](./showResourcesForAllAccounts_200_response_oneOf_inner_annotations_inner)
 - [showResourcesForAllAccounts_200_response_oneOf_inner_permissions_inner](./showResourcesForAllAccounts_200_response_oneOf_inner_permissions_inner)
 - [showResourcesForAllAccounts_200_response_oneOf_inner_policy_versions_inner](./showResourcesForAllAccounts_200_response_oneOf_inner_policy_versions_inner)
 - [showResourcesForAllAccounts_200_response_oneOf_inner_secrets_inner](./showResourcesForAllAccounts_200_response_oneOf_inner_secrets_inner)
 - [sign_201_response](./sign_201_response)
 - [whoAmI_200_response](./whoAmI_200_response)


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

