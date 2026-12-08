# About eHerkenning

eHerkenning is the Dutch login standard for businesses and other organizations. Citizens use DigiD to log in to online services. Employees, entrepreneurs and representatives use eHerkenning when they act **on behalf of an organization**.

With eHerkenning, your service learns two things in one login: **who** is logging in, and **which organization** they are allowed to represent.

## Who uses it

* **Users:** employees, entrepreneurs, and intermediaries such as accountants who act for an organization.
* **Service providers:** government bodies and private organizations that offer online services to businesses, for example for permits, grants or tax matters.

## How it works

eHerkenning is a network of participants that work together under one set of agreements, the [Electronic Access Services Trust Framework (eTD)](https://afsprakenstelsel.etoegang.nl/). Logius manages this trust framework. Always use the most recent version, published at [afsprakenstelsel.etoegang.nl](https://afsprakenstelsel.etoegang.nl/).

| Role                       | What it does                                                            |
| -------------------------- | ----------------------------------------------------------------------- |
| **Service provider** (you) | Offers the online service and decides which level of assurance it needs |
| **Broker** (Simptel)       | Connects your service to the eHerkenning network                        |
| **Authentication service** | Verifies the identity of the user who logs in                           |
| **Authorization register** | Records who may act on behalf of which organization                     |
| **Means issuer**           | Issues login means, such as an app or token, to users                   |

When a user logs in:

1. The user selects eHerkenning on your website.
2. The European Identity Hub sends the user to their own eHerkenning provider.
3. The user logs in, and the network checks that they are authorized to act for the organization, for **your** service.
4. The European Identity Hub sends you the result: the organization (for example its Chamber of Commerce number), the level of assurance and, if requested, extra data. Organizations without a Chamber of Commerce number, such as foreign organizations and intermediaries, can also use eHerkenning; your application then receives another identifier of the organization. Check the identifiers in the [attribute catalog](https://afsprakenstelsel.etoegang.nl/Startpagina/as/attribuutcatalogus).

## Authorizations

A user can only log in to your service if they have an **authorization** for it. An administrator at their organization registers this authorization at an authorization register.

* Each service needs its own authorization.
* An authorization can be limited to one branch of an organization.
* An intermediary, such as an accountant, can act for another organization with a chain authorization.

This is why your service name and description matter: administrators use them to decide whether to grant an authorization.

## Levels of assurance

The level of assurance shows how reliably the user's identity was checked. You choose the level for each service, based on a risk analysis.

| Level    | Login                                                                     | eIDAS equivalent |
| -------- | ------------------------------------------------------------------------- | ---------------- |
| **EH2+** | Two-factor login, for example password plus SMS code                      | Low              |
| **EH3**  | Two-factor login, after an identity check against an official ID document | Substantial      |
| **EH4**  | Login with a PKIoverheid certificate on a smart card or USB token         | High             |

EH3 is the most widely used level. A user with a higher-level login means can also log in to services at a lower level.

{% hint style="warning" %}
You can't change the level of assurance of a published service. A different level needs a new service, and users need new authorizations for it.
{% endhint %}

## Choose a broker

Service providers connect to eHerkenning through a broker. eHerkenning publishes the list of approved brokers on its website: see [Approved eHerkenning brokers](https://www.eherkenning.nl/nl/contact/erkende-eherkenning-makelaars). The European Identity Hub is going through admission as a broker under the trust framework, so Simptel appears on this list once admission is complete. All approved brokers meet the same requirements of the trust framework, so the differences are in the service around the connection. Compare brokers on:

| What to compare | How the European Identity Hub handles it |
| --- | --- |
| **Price**, one-time and recurring | Set out in your agreement with us. See [Service Specific Terms](https://docs.simptel.com/legal/service-specific-terms). |
| **Custom work** | Our developer program supports the developers of your application. See [Choose your implementation](../implementation/README.md). |
| **Level of support** | Defined support hours, response times and a 24/7 route for incidents. See [Get support](../support/get-support-and-report-incidents.md). |
| **Service level agreement** | Availability, performance and support targets are fixed in our [Service Level Agreement](https://docs.simptel.com/legal/service-level-agreement-european-identity-hub). |
| **Your software supplier** | We work directly with your software supplier or developers, and TF Platform gives them an OpenID Connect sign-in. |

Already connected through another broker? See [Migrate from another broker or run alongside it](../get-started/migrate-from-another-broker.md).

## Get started

* <a href="../get-started/onboard-as-a-service-provider.md" target="_blank">Onboard as a service provider</a>
* <a href="../configure/publish-and-manage-services.md" target="_blank">Publish and manage your services</a>
* <a href="../implementation/connect-your-own-saml-application.md" target="_blank">Connect your application</a>

For general information, see [eherkenning.nl](https://www.eherkenning.nl/en).

## Next steps

* [Enable eHerkenning](../configure/enable-eherkenning.md)
* [Onboard as a service provider](../get-started/onboard-as-a-service-provider.md)
