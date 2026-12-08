---
description: >-
  An overview of what your organization can do with the European Identity Hub, and
  how the European Identity Hub, Simptel and the eHerkenning network work together.
---

# What you can do with the European Identity Hub

The **European Identity Hub** connects your online services to the Dutch eHerkenning network and to European login (eIDAS). You connect once to the European Identity Hub. We take care of the connection to all admitted authentication services, authorization registers and the Dutch eIDAS connection.

## What your organization can do

| You want to | With the European Identity Hub | Guide |
| --- | --- | --- |
| Let people log in on behalf of an organization | Users log in with **eHerkenning** at the level of assurance that your service requires: EH2+, EH3 or EH4 | [eHerkenning](about-eherkenning.md) |
| Serve users from other European countries | The same connection also offers **European login (eIDAS)**. You don't need a second integration | [European login (eIDAS)](about-european-login.md) |
| Know who is acting | Receive the identifier of the represented organization and, when you need them, extra attributes such as the name of the acting person | [Request additional attributes](../configure/request-additional-attributes.md) |
| Offer several services | Publish each service with its own level of assurance, attributes and web addresses in the service catalog | [Publish and manage services](../configure/publish-and-manage-services.md) |
| Connect the way that suits you | Connect your own SAML application, Keycloak, or the Human Identity Hub of TF Platform | [Choose your implementation](../implementation/README.md) |
| Test before you go live | Every change is set up in **pre-production** first, connected to the eHerkenning test network. Production follows after your written approval | [Test your connection and go live](../implementation/test-and-go-live.md) |
| See how your services perform | The **Service Provider Console** shows your logins, success rate, services, clients and certificates | [Service Provider Console](../console/README.md) |
| Stay in control of certificates | The console shows which certificates are valid, expiring or expired, and which clients and services use them | [Renew and replace certificates](../configure/renew-and-replace-certificates.md) |
| Switch broker or add redundancy | Already have a broker? We help you migrate without new authorizations, or run next to your current broker for redundancy | [Migrate from another broker](../get-started/migrate-from-another-broker.md) |
| Get the right certificates | We partner with PKIpartners, who help you order and renew your PKIoverheid certificates | [Request a PKIoverheid certificate](../configure/request-a-pkioverheid-certificate.md) |
| Work with your own developers or software supplier | Developers who build for service providers can join our developer program | [Choose your implementation](../implementation/README.md#developer-program) |
| Meet your audit requirements | We support you and your auditor with the information about our part of the login chain that you need for your third-party memorandum (TPM) | [Security, privacy and compliance](../support/security-privacy-and-compliance.md#support-for-your-audit) |
| Carry out your due diligence on us | Our trust center shows our certifications, policies and compliance documents | [trust.simptel.com](https://trust.simptel.com) |
| Get help when you need it | A support portal on working days, a 24/7 emergency route for calamities and a public availability page | [Get support and report incidents](../support/get-support-and-report-incidents.md) |

## How the pieces fit together

* **You** are the service provider. You own your online service and decide who may use it.
* **Simptel Services B.V.** is your broker. We are admitted to the eHerkenning trust framework, verify your organization, publish your services and route every login.
* **Authentication services and authorization registers** verify the person who logs in and check that they may act for the organization.
* **Logius** manages the trust framework and the network service catalog.

Because the trust framework sets the rules for every participant, the European Identity Hub works the same way for every service provider: the same checks, the same service levels and the same security requirements. You find what is expected of you in [Your obligations as a service provider](../get-started/your-obligations-as-a-service-provider.md).

## Pre-production and production

We set up every change twice:

1. **Pre-production**: a test environment connected to the eHerkenning test network. You always test here first.
2. **Production**: the live environment. We only make a change here after it has passed the test in pre-production and you approve it in writing.

There are no exceptions: a new connection, a new service, a new attribute and a certificate change all go through pre-production first, also when the change is small or urgent. We support you in moving each change to production. See [Test your connection and go live](../implementation/test-and-go-live.md).

Use separate keys and certificates for each environment. Never use a production private key in pre-production.

## How a change reaches the eHerkenning network

Many changes, such as a new service, a new attribute or a new encryption certificate, appear in the public **service catalog**. Such a change takes effect in stages:

| Stage                   | What happens                                                                          | Time limit set by the trust framework                                |
| ----------------------- | ------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| 1. We publish           | We add the change to our signed catalog file                                          | Within **2 working days** after we receive your complete information |
| 2. Logius collects      | Logius, the scheme operator, merges the files of all brokers into one network catalog | Every **15 minutes**                                                 |
| 3. The network loads it | All other participants load the new network catalog                                   | Within **2 hours** after publication                                 |

You can check the result yourself in the public network catalog:

* Production: `https://aggregator.etoegang.nl/1.13/servicecatalog.xml`
* Test network: `https://aggregator.etoegang.nl/test/1.13/servicecatalog.xml`

{% hint style="warning" %}
Wait at least 2 hours after your change appears in the network catalog before you tell users that it works. There is no emergency route that skips these stages.
{% endhint %}

## What the European Identity Hub doesn't do

* **You don't change the configuration yourself.** You request every change through a ticket, and we make it for you. The Service Provider Console shows your configuration and lets you send requests.
* **We don't grant access to your application.** A successful login proves who is acting and for which organization. Your application decides what the user may do.
* **The European Identity Hub doesn't offer DigiD, DigiD Machtigen or the EU Digital Identity Wallet yet.** These login methods are planned: DigiD and DigiD Machtigen come with interface version 1.15, with a target of the first half of 2027. See [Supported specifications and login methods](../reference/supported-specifications-and-login-methods.md).
* **European login is not the European Commission's "EU Login".** For the difference, see [About European login](about-european-login.md).

## Next steps

* New to the European Identity Hub? Start with [Onboard as a service provider](../get-started/onboard-as-a-service-provider.md).
* Already connected through another broker? [Migrate or run alongside it](../get-started/migrate-from-another-broker.md) for redundancy.
* Already onboarded? [Sign in to the Service Provider Console](../console/sign-in-to-the-service-provider-console.md).
