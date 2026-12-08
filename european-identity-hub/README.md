# European Identity Hub

The **European Identity Hub** lets users log in to your online services with **eHerkenning** and, where your service qualifies, with **European login (eIDAS)**. In the eHerkenning trust framework, Simptel Services B.V. is your **broker** and you are the **service provider**.

These guides are for the people in your organization who decide on, build and run your eHerkenning login.

## Start here

| You are | Start with |
| --- | --- |
| Deciding whether the European Identity Hub fits your organization | [What you can do with the European Identity Hub](overview/what-you-can-do-with-the-eid-hub.md) |
| Already connected through another broker | [Migrate from another broker or run alongside it](get-started/migrate-from-another-broker.md) |
| Contract owner, starting the onboarding | [Onboard as a service provider](get-started/onboard-as-a-service-provider.md) |
| Developer or administrator, building the connection | [Choose your implementation](implementation/README.md) |
| Service owner, describing your services | [Publish and manage services](configure/publish-and-manage-services.md) |
| Already live, checking how things run | [About the Service Provider Console](console/README.md) |
| Checking which versions and login methods we support | [Supported specifications and login methods](reference/supported-specifications-and-login-methods.md) |
| Facing a problem | [Troubleshoot login problems](support/troubleshoot-login-problems.md) |

## Your journey

1. **Understand** what the European Identity Hub offers: [What you can do with the European Identity Hub](overview/what-you-can-do-with-the-eid-hub.md), [About eHerkenning](overview/about-eherkenning.md) and [About European login](overview/about-european-login.md).
2. **Get started**: [onboard](get-started/onboard-as-a-service-provider.md), read [your obligations](get-started/your-obligations-as-a-service-provider.md) and [check your verification status](get-started/check-your-verification-status.md).
3. **Configure** [eHerkenning](configure/enable-eherkenning.md), your [services](configure/publish-and-manage-services.md), [attributes](configure/request-additional-attributes.md) and [certificates](configure/request-a-pkioverheid-certificate.md).
4. **Implement** with [your own SAML application](implementation/connect-your-own-saml-application.md), [Keycloak](implementation/keycloak.md) or [TF Platform](implementation/tf-platform.md).
5. **Test, rehearse and go live**: test in pre-production, run a dry run of the go-live, and move to production with our support. See [Test your connection and go live](implementation/test-and-go-live.md).
6. **Operate**: [monitor in the console](console/monitor-your-logins-services-and-certificates.md), [renew certificates](configure/renew-and-replace-certificates.md) and [get support](support/get-support-and-report-incidents.md).

## What to request from us

You request every change through a ticket, and we make it for you: in pre-production first, then in production after you approve.

| Change | Guide |
| --- | --- |
| Register your organization as a service provider | [Onboard as a service provider](get-started/onboard-as-a-service-provider.md) |
| Change your organization details, such as name, website or contacts | [Request changes from the console](console/request-changes-from-the-console.md) |
| Add, change, replace, suspend or delete a service | [Publish and manage services](configure/publish-and-manage-services.md) |
| Add, change or remove attributes | [Request additional attributes](configure/request-additional-attributes.md) |
| Switch on eHerkenning for a service | [Enable eHerkenning](configure/enable-eherkenning.md) |
| Connect your OpenID provider for the console | [Connect your OpenID provider](console/connect-your-openid-provider.md) |
| Switch on European login | [Enable European login](configure/enable-european-login.md) |
| Add, renew or remove a certificate | [Renew and replace certificates](configure/renew-and-replace-certificates.md) |
| Connect your application or move to production | [Test your connection and go live](implementation/test-and-go-live.md) |
| Move your services from another broker to us, or add us next to it | [Migrate from another broker or run alongside it](get-started/migrate-from-another-broker.md) |
| End your agreement | [Offboard as a service provider](support/offboard-as-a-service-provider.md) |

## Contact us

| For | Use |
| --- | --- |
| All requests and questions | Support portal: **eid-support@simptel.com** (working days, 09:00 to 17:00) |
| Calamities and security incidents | The 24/7 emergency route in your Agreements and Procedures File |
| Current status and maintenance | [simptel.statuspage.io](https://simptel.statuspage.io) |

{% hint style="danger" %}
Never send us a private key, a passphrase, a `.p12` or `.pfx` file, or a copy of an identity document. We never ask for them.
{% endhint %}

## Next steps

* [What you can do with the European Identity Hub](overview/what-you-can-do-with-the-eid-hub.md)
* [Onboard as a service provider](get-started/onboard-as-a-service-provider.md)
* [Migrate from another broker or run alongside it](get-started/migrate-from-another-broker.md)
* [Choose your implementation](implementation/README.md)
