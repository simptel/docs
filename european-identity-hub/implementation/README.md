---
description: >-
  Choose how you connect your application to the European Identity Hub: your own SAML
  application, Keycloak or TF Platform.
---

# Choose your implementation

Every implementation connects to the European Identity Hub in the same way, as set by the eHerkenning trust framework: **SAML 2.0**, with requests through **HTTP-POST, HTTP-Redirect or SOAP**, responses through the **HTTP-Artifact** binding, signed messages, and **mutual TLS (mTLS)** for all server-to-server traffic. What differs is who builds and runs that connection.

| Implementation | Choose it when | Who builds the SAML connection | Guide |
| --- | --- | --- | --- |
| **Your own SAML application** | Your application, or the SAML library it uses, talks to the European Identity Hub directly | You | [Connect your own SAML application](connect-your-own-saml-application.md) |
| **Keycloak** | Your applications already log in through Keycloak, and Keycloak becomes the bridge to the European Identity Hub | You configure Keycloak | [Connect Keycloak](keycloak.md) |
| **TF Platform** | You want your applications to log in with OpenID Connect: TF Platform maps the SAML connection to OpenID Connect, so your developers need no SAML knowledge | Simptel, as part of TF Platform | [Use the European Identity Hub with TF Platform](tf-platform.md) |

## What every implementation needs

Whatever you choose, you need:

1. An approved onboarding: see [Onboard as a service provider](../get-started/onboard-as-a-service-provider.md) and [Check your verification status](../get-started/check-your-verification-status.md).
2. PKIoverheid certificates for signing, encryption and TLS: see [Request a PKIoverheid certificate](../configure/request-a-pkioverheid-certificate.md).
3. At least one published service: see [Publish and manage services](../configure/publish-and-manage-services.md).
4. A successful test in pre-production before production: see [Test your connection and go live](test-and-go-live.md).

## Developer program

We work together with the developers and software suppliers who build applications for service providers. If you develop or maintain software that connects to the European Identity Hub for one or more service providers, contact us at **eid-support@simptel.com** to join our developer program. We help you with the design of your connection, testing in pre-production and the go-live of the service providers you work for.


If you also resell the European Identity Hub as a partner, the trust framework sets [requirements for external sales channels](https://afsprakenstelsel.etoegang.nl/Startpagina/as/eisen-communicatie-bij-samenwerking-met-externe-ve). In short: state in all your communication, and on the home page of your website, that you are a reseller of the recognized eHerkenning provider Simptel Services B.V.; show our logo next to the eHerkenning logo; don't use the eHerkenning marks in a domain name or business name; don't use the terms "recognized" or "provider" for yourself; don't present us as the only seller of eHerkenning; and be clear about all costs. We check this with you before you start.
## Steps on the side of your software supplier

Our guides describe what the European Identity Hub requires and which values you need. For the screens and commands of your own software, such as Keycloak, follow the documentation of that software. Our guides link to it where it helps.

## Next steps

* [Onboard as a service provider](../get-started/onboard-as-a-service-provider.md)
* [Enable eHerkenning](../configure/enable-eherkenning.md)
* [Test your connection and go live](test-and-go-live.md)
