---
description: >-
  An overview of what your organization can do with the Simptel eID Hub, and
  how the eID Hub, Simptel and the eHerkenning network work together.
---

# What you can do with the eID Hub

The **Simptel eID Hub** connects your online services to the Dutch eHerkenning network and to European login (eIDAS). You connect once to the eID Hub. We take care of the connection to all admitted authentication services, authorization registers and the Dutch eIDAS connection.

## What your organization can do

| You want to | With the eID Hub | Guide |
| --- | --- | --- |
| Let people log in on behalf of an organization | Users log in with **eHerkenning** at the level of assurance that your service requires: EH2+, EH3 or EH4 | [eHerkenning](2.-logging-in/login-methods/eherkenning.md) |
| Serve users from other European countries | The same connection also offers **European login (eIDAS)**. You don't need a second integration | [European login (eIDAS)](2.-logging-in/login-methods/european-login-eidas.md) |
| Know who is acting | Receive the identifier of the represented organization and, when you need them, extra attributes such as the name of the acting person | [Request additional attributes](2.-logging-in/request-additional-attributes.md) |
| Offer several services | Publish each service with its own level of assurance, attributes and web addresses in the service catalog | [Publish and manage services](3.-services/publish-and-manage-services.md) |
| Test before you go live | Every change is set up in **pre-production** first, connected to the eHerkenning test network. Production follows after your written approval | [Connect your application](3.-services/connect-your-application.md) |
| See how your services perform | The **Service Provider Console** shows your logins, success rate, services, clients and certificates | [Service Provider Console](7.-service-provider-console/README.md) |
| Stay in control of certificates | The console shows which certificates are valid, expiring or expired, and which clients and services use them | [Renew and replace certificates](4.-certificates/renew-and-replace-certificates.md) |
| Get help when you need it | A support portal on working days, a 24/7 emergency route for calamities and a public availability page | [Get support and report incidents](6.-support-and-service/get-support-and-report-incidents.md) |

## How the pieces fit together

* **You** are the service provider (_dienstverlener_). You own your online service and decide who may use it.
* **Simptel Services B.V.** is your broker (_herkenningsmakelaar_). We are admitted to the eHerkenning trust framework, verify your organization, publish your services and route every login.
* **Authentication services and authorization registers** verify the person who logs in and check that they may act for the organization.
* **Logius** manages the trust framework and the network service catalog.

Because the trust framework sets the rules for every participant, the eID Hub works the same way for every service provider: the same checks, the same service levels and the same security requirements. You find what is expected of you in [Your obligations as a service provider](1.-getting-started/your-obligations-as-a-service-provider.md).

## What the eID Hub doesn't do

* **You don't change the configuration yourself.** You request every change through a ticket, and we make it for you. The Service Provider Console shows your configuration and lets you send requests.
* **We don't grant access to your application.** A successful login proves who is acting and for which organization. Your application decides what the user may do.
* **The eID Hub doesn't offer DigiD or the European Commission's "EU Login".** See [DigiD](2.-logging-in/login-methods/digid.md) and [European login (eIDAS)](2.-logging-in/login-methods/european-login-eidas.md).

## Next steps

* New to the eID Hub? Start with [Onboard as a service provider](1.-getting-started/onboard-as-a-service-provider.md).
* Already onboarded? [Sign in to the Service Provider Console](7.-service-provider-console/sign-in-to-the-service-provider-console.md).
