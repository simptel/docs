---
description: >-
  How to connect Keycloak to the European Identity Hub as a SAML identity provider, so that
  the applications behind Keycloak can offer eHerkenning and European login.
---

# Connect Keycloak

In this setup, **Keycloak** is the bridge between your applications and the European Identity Hub. Your applications log in through Keycloak, for example with OpenID Connect. Keycloak connects to the European Identity Hub as a SAML service provider, through its identity brokering feature.

{% hint style="info" %}
**Who is this for?** Keycloak administrators. For the screens and options of Keycloak itself, follow the [Keycloak Server Administration Guide](https://www.keycloak.org/docs/latest/server_admin/index.html), section _SAML v2.0 Identity Providers_.
{% endhint %}

{% hint style="info" %}
**Tested with Keycloak 26.x.** Keycloak can send login requests with HTTP-POST or HTTP-Redirect, which the European Identity Hub accepts. The European Identity Hub sends the login result with the **HTTP-Artifact binding**: Keycloak fetches the result from us with a SOAP `ArtifactResolve` request over mutual TLS (mTLS). We have tested this with Keycloak 26.x. Use Keycloak 26.x, and configure the TLS client certificate as described in [Configure mutual TLS for the artifact resolution call](#configure-mutual-tls-for-the-artifact-resolution-call).
{% endhint %}

## Before you begin

* You have completed the steps in [What every implementation needs](README.md#what-every-implementation-needs).
* You use a separate Keycloak realm, or at least separate identity provider entries, for pre-production and production.
* You run Keycloak 26.x.
* Your signing and encryption key pairs with their PKIoverheid certificates are available to Keycloak.
* Your PKIoverheid TLS client certificate and its private key are in a Java keystore that Keycloak can read. Keycloak presents this certificate when it fetches the login result from us.

## Configure mutual TLS for the artifact resolution call

Keycloak makes the `ArtifactResolve` call with its outgoing HTTP client. Give that client your TLS client certificate with these server options (see [Configuring outgoing HTTP requests](https://www.keycloak.org/server/outgoinghttp) in the Keycloak documentation):

| Option | Value |
| --- | --- |
| `spi-connections-http-client--default--client-keystore` | Path to the Java keystore with your TLS client certificate and private key |
| `spi-connections-http-client--default--client-keystore-password` | Password of the keystore |
| `spi-connections-http-client--default--client-key-password` | Password of the private key |

These options apply to all outgoing requests of the Keycloak server. For mutual TLS on the endpoints of Keycloak itself, see [Configuring trusted certificates for mTLS](https://www.keycloak.org/server/mutual-tls).


## Step 1: Request your connection

Request the connection as described in [Connect your own SAML application, step 1](connect-your-own-saml-application.md#step-1-request-your-connection). Use the Keycloak values:

| Information | Keycloak value |
| --- | --- |
| **Entity ID** | The **Service Provider Entity ID** of the identity provider in Keycloak. Set it to your eTD entity ID, in the format `urn:etoegang:DV:<OIN>:entities:<number>`, instead of the Keycloak default |
| **ACS address** | The redirect URI of the identity provider in Keycloak, as shown in its SAML service provider metadata |
| **Signed metadata** | Your own signed metadata file that meets [step 2 of the SAML guide](connect-your-own-saml-application.md#step-2-create-and-sign-your-metadata). Don't send the metadata that Keycloak generates without checking it: it must contain only the elements we list there |

We send you our broker metadata, our TLS trust information and your index numbers.

## Step 2: Add the European Identity Hub as a SAML identity provider

In Keycloak, add a **SAML v2.0** identity provider and import our broker metadata. Then check these settings:

| European Identity Hub requirement | Keycloak setting | Value |
| --- | --- | --- |
| Your entity ID | **Service Provider Entity ID** | `urn:etoegang:DV:<OIN>:entities:<number>` |
| Our login address | **Single Sign-On Service URL** | From our broker metadata |
| Signed login requests, RSA-SHA256 | **Want AuthnRequests Signed** and **Signature Algorithm** | On, `RSA_SHA256` |
| Only our certificates are trusted | **Validate Signature** and **Validating X509 Certificate** | On, with the signing certificates from our broker metadata only |
| The service the user logs in to | **Attribute Consuming Service Index** | The index we gave you for the service |
| Minimum level of assurance, if you request one | **Requested AuthnContext Constraints** | Comparison **Minimum**, with a level not higher than the level of your service |
| No `NameIDPolicy` in the request | **NameID Policy Format** | Make sure your setup doesn't send a `NameIDPolicy`; check the request in pre-production |
| Users must be able to log in again when needed | **Force Authentication** | On, only if your service requires a fresh login |

Keep **one identity provider entry per service and environment**, so that each entry always sends the right index.

## Step 3: Map the login result

* Use the identifier of the represented organization, for example the Chamber of Commerce number, as the basis for linking the user. Don't use it as the primary key of the user in Keycloak.
* Map the attributes you requested with identity provider mappers.
* Pass the organization, the service and the level of assurance to your applications, for example as token claims, so that your applications can decide what the user may do.

The checks that your application must make are in [Connect your own SAML application, step 6](connect-your-own-saml-application.md#step-6-check-the-result-before-you-log-the-user-in). With Keycloak, Keycloak makes the protocol checks, and your applications make the checks on organization, service and level of assurance.

## Step 4: Offer logout

Configure the **Single Logout Service URL** from our broker metadata, and make sure your applications end their own session first. See [Connect your own SAML application, step 8](connect-your-own-saml-application.md#step-8-offer-logout).

## Step 5: Test and go live

Run the tests in [Test your connection and go live](test-and-go-live.md), first in pre-production. Keep the Keycloak realm export and the SAML request and response logs (without personal data) as evidence of your tests.

## Related

* [Keycloak Server Administration Guide](https://www.keycloak.org/docs/latest/server_admin/index.html)
* [Request additional attributes](../configure/request-additional-attributes.md)
* [Troubleshoot login problems](../support/troubleshoot-login-problems.md)
