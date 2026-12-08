---
description: >-
  How to offer eHerkenning and European login in your applications through the
  Human Identity Hub of TF Platform.
---

# Use the European Identity Hub with TF Platform

If your applications use the **Human Identity Hub** of TF Platform for login, you don't build a SAML connection yourself. eHerkenning and European login are available in the Human Identity Hub as **external authenticators** (government identity providers). Simptel connects them to the European Identity Hub for you.

**TF Platform maps SAML to OpenID Connect.** The European Identity Hub speaks SAML, with responses through the HTTP-Artifact binding over mutual TLS (mTLS), as the trust framework requires. TF Platform handles that SAML connection and gives your applications a standard **OpenID Connect** login. Your developers use any OpenID Connect library, with no SAML, no artifact resolution and no PKIoverheid certificates in your application.

{% hint style="info" %}
**Who is this for?** Administrators of a TF Platform organization and tenant. For the screens of TF Platform, see the [TF Platform documentation](https://docs.simptel.com/console) and the [Human Identity Hub documentation](https://docs.simptel.com/human-identity-hub).
{% endhint %}

## What stays the same

You are still the **service provider** in the eHerkenning trust framework. Your organization is verified, your services are published in the service catalog under your organization, and the obligations in [Your obligations as a service provider](../get-started/your-obligations-as-a-service-provider.md) apply to you.

## What is different

| Topic | Your own SAML application | TF Platform |
| --- | --- | --- |
| SAML connection, metadata, artifact resolution | You build and run it | Simptel runs it as part of TF Platform |
| Protocol for your application | SAML 2.0: requests through HTTP-POST, HTTP-Redirect or SOAP, responses through HTTP-Artifact, mTLS | OpenID Connect |
| Login result | Your application checks the SAML result | The Human Identity Hub checks the SAML result and passes the user to your application in OpenID Connect tokens |
| PKIoverheid certificates | You install your certificates in your application | You request your own PKIoverheid certificates and upload them to your TF Platform tenant yourself, for the connection between TF Platform and the European Identity Hub. Simptel uses its own PKIoverheid certificates for the connection between the European Identity Hub and the rest of the network |
| Turning eHerkenning or European login on or off | In your application | As an external authenticator at tenant level, if your tenant policy allows it |

## Steps

1. **Onboard as a service provider.** Follow [Onboard as a service provider](../get-started/onboard-as-a-service-provider.md). In your request, say that you use TF Platform and give the name of your TF Platform organization and tenant.
2. **Add your PKIoverheid certificates to your tenant.** You need signing, encryption and TLS client certificates, with a separate key pair for pre-production and production; see [Request a PKIoverheid certificate](../configure/request-a-pkioverheid-certificate.md). You add them to your pre-production and production tenant yourself, in one of two ways:
   * **Generate the key pair in TF Platform (recommended).** TF Platform creates the key pair and a certificate signing request (CSR). You have the certificate issued with that CSR and upload only the certificate. The private key never leaves TF Platform.
   * **Upload your own key pair.** You create the key pair yourself, have the certificate issued, and upload the certificate with its private key.

   Never send a private key to Simptel, by email, in a ticket or in any other way. Simptel never asks for it. For renewal, see [Renew and replace certificates](../configure/renew-and-replace-certificates.md).
3. **Publish your services.** Give us the details of each service as described in [Publish and manage services](../configure/publish-and-manage-services.md).
4. **Enable the external authenticator.** In the tenant of your Human Identity Hub, enable eHerkenning and, if your service qualifies, European login. Authenticators are configured at tenant level; see the [Human Identity Hub documentation](https://docs.simptel.com/human-identity-hub) for your tenant policy.
5. **Connect your applications with OpenID Connect.** Register each application as an OpenID Connect client in your tenant and use a standard OpenID Connect library. See the [Human Identity Hub documentation](https://docs.simptel.com/human-identity-hub) for the client settings and the claims you receive.
6. **Decide what users may do.** A successful login proves who is acting and for which organization. Set the roles and permissions in your application or in TF Platform.
7. **Test and go live.** Run the tests and the dry run in [Test your connection and go live](test-and-go-live.md) with your pre-production tenant. We support you in moving to production after all tests and the dry run have passed.

## Related

* [What you can do with the European Identity Hub](../overview/what-you-can-do-with-the-eid-hub.md)
* [Enable European login](../configure/enable-european-login.md)
