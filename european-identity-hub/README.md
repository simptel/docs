# European Identity Broker Console

These guides explain how your organization can use the **Simptel eID Hub** so that users can log in to your online services with **eHerkenning** and, where applicable, with **European login (eIDAS)**.

In the eHerkenning trust framework, Simptel Services B.V. acts as your **broker** (_herkenningsmakelaar_). You are the **service provider** (_dienstverlener_).

{% hint style="info" %}
**Every change is a manual request.** You don't make changes in the eID Hub or the Service Provider Console yourself. The console shows your configuration and performance. You request each change through a ticket, and Simptel Services makes it for you: in pre-production first, then in production after you approve.
{% endhint %}

## Your journey at a glance

| What you do                                                                               | Guide                                                                                                                                                                      |
| ----------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| See what the eID Hub can do for your organization | <a href="european-identity-broker-console/what-you-can-do-with-the-eid-hub.md" target="_blank">What you can do with the eID Hub</a> |
| Become a customer: request onboarding, sign the agreement and the self-declaration        | <a href="european-identity-broker-console/1.-getting-started/onboard-as-a-service-provider.md" target="_blank">Onboard as a service provider</a>                           |
| Know what the trust framework expects from you, and what you can expect from us            | <a href="european-identity-broker-console/1.-getting-started/your-obligations-as-a-service-provider.md" target="_blank">Your obligations as a service provider</a>          |
| Optional: receive more data about the user, such as a name or VAT number                  | <a href="european-identity-broker-console/2.-logging-in/request-additional-attributes.md" target="_blank">Request additional attributes</a>                                |
| Give us the details of your service(s) so that we can publish them in the service catalog | <a href="european-identity-broker-console/3.-services/publish-and-manage-services.md" target="_blank">Publish and manage your services</a>                                 |
| Connect your application, test it, and go live                                            | <a href="european-identity-broker-console/3.-services/connect-your-application.md" target="_blank">Connect your application to eHerkenning and European login</a>          |
| Renew certificates before they expire                                                     | <a href="european-identity-broker-console/4.-certificates/renew-and-replace-certificates.md#your-responsibilities" target="_blank">Renew and replace your certificates</a> |
| Order your PKIoverheid certificates from a certificate provider                           | <a href="european-identity-broker-console/4.-certificates/request-a-pkioverheid-certificate.md" target="_blank">Request a PKIoverheid certificate</a>                      |
| Follow your verification, logins, services and certificates in the Service Provider Console | <a href="european-identity-broker-console/7.-service-provider-console/README.md" target="_blank">Service Provider Console</a> |
| Stop your services or move them to another broker                                         | <a href="european-identity-broker-console/5.-leaving/offboard-as-a-service-provider.md" target="_blank">Offboard as a service provider</a>                                 |

Dutch terms used in contracts and trust framework documents are listed in the <a href="european-identity-broker-console/glossary.md" target="_blank">Glossary</a>.

## What to request manually

Open a ticket for any of these changes. We make the change and confirm it in your ticket.

| Change                                                                            | Where it's explained                                                                                                                                 |
| --------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| Register your organization as a service provider                                  | <a href="european-identity-broker-console/1.-getting-started/onboard-as-a-service-provider.md" target="_blank">Onboard as a service provider</a>     |
| Change your organization details, such as display name, website or contacts       | <a href="european-identity-broker-console/2.-logging-in/request-additional-attributes.md" target="_blank">Change your organization details</a>       |
| Add, change, replace, suspend or delete a service                                 | <a href="european-identity-broker-console/3.-services/publish-and-manage-services.md" target="_blank">Publish and manage your services</a>           |
| Add, renew or remove a certificate                                                | <a href="european-identity-broker-console/4.-certificates/renew-and-replace-certificates.md" target="_blank">Renew and replace your certificates</a> |
| Connect your application, or switch on European login                             | <a href="european-identity-broker-console/3.-services/connect-your-application.md" target="_blank">Connect your application</a>                      |
| Add, change or remove attributes                                                  | <a href="european-identity-broker-console/2.-logging-in/request-additional-attributes.md" target="_blank">Request additional attributes</a>          |
| Remove your organization from the Service Provider Console and end your agreement | <a href="european-identity-broker-console/5.-leaving/offboard-as-a-service-provider.md" target="_blank">Offboard as a service provider</a>           |

## Pre-production and production

We set up every change twice:

1. **Pre-production**: a test environment connected to the eHerkenning test network. You test here first.
2. **Production**: the live environment. We only make a change here after you approve it in writing.

Use separate keys and certificates for each environment. Never use a production private key in pre-production.

## How changes reach the eHerkenning network

Many changes, such as a new service, a new attribute or a new encryption certificate, appear in the public **service catalog** (_dienstencatalogus_). Such a change takes effect in stages:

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

## Contact us

| For                        | Use                                         |
| -------------------------- | ------------------------------------------- |
| All requests and questions | Support portal: **eid-support@simptel.com** (working days, 09:00 to 17:00) |
| Calamities and security incidents | The 24/7 emergency route in your _Dossier Afspraken en Procedures_ |

For response times, incidents and maintenance, see <a href="european-identity-broker-console/6.-support-and-service/get-support-and-report-incidents.md" target="_blank">Get support and report incidents</a> and <a href="european-identity-broker-console/6.-support-and-service/service-levels.md" target="_blank">Service levels</a>.

{% hint style="danger" %}
Never send us a private key, a passphrase, a `.p12` or `.pfx` file, or a copy of an identity document. We never ask for them.
{% endhint %}

