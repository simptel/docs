---
description: >-
  Already connected to eHerkenning through another broker? Migrate to the
  European Identity Hub without new authorizations for your users, or run the European Identity Hub next to
  your current broker for redundancy.
---

# Migrate from another broker or run alongside it

Do you already offer eHerkenning through another broker? We can help you in two ways:

| Option | What it means | When to choose it |
| --- | --- | --- |
| **Migrate** | Your services move to the European Identity Hub. Your current broker stops serving them after an agreed moment. | You want one broker, and that broker is Simptel. |
| **Run alongside** | The European Identity Hub is added as an extra broker for your services, next to your current broker. | You want a second route for redundancy, so that your users can still log in when one broker has a disruption. |

In both options your services **keep their ServiceUUID**. Your users' existing authorizations keep working, so they don't need to register new ones.

{% hint style="info" %}
**Who is this for?** Contract owners and technical administrators of service providers that are already connected to eHerkenning through another broker.
{% endhint %}

## Before you start

* Check the notice period and the end date in the agreement with your current broker, if you plan to migrate.
* Make a list of your services with their ServiceID and ServiceUUID, per environment. Your current broker or the public network catalog can give you these.
* Tell your current broker about your plans. Its cooperation is needed for the catalog changes at the switch.
* Want to compare brokers first? The European Identity Hub is going through admission as a broker, and eHerkenning publishes the approved brokers at [Approved eHerkenning brokers](https://www.eherkenning.nl/nl/contact/erkende-eherkenning-makelaars).

## How it works

1. **Onboard with us.** You follow the normal onboarding, including our checks of your organization. See [Onboard as a service provider](onboard-as-a-service-provider.md). Mention in your onboarding request that you migrate or want to run alongside, and add your list of services.
2. **We add the European Identity Hub as an additional broker** for your existing services, in pre-production first. Your services keep their ServiceUUID.
3. **Connect your application to the European Identity Hub** next to your current connection. Each broker is a separate connection in your application, with its own metadata. See [Choose your implementation](../implementation/README.md).
4. **Test in pre-production and run the dry run** together with us. See [Test your connection and go live](../implementation/test-and-go-live.md).
5. **Go live in production** as an additional broker. Your current broker keeps working as before.

Then, depending on your choice:

* **Migrate:** at the agreed moment, the European Identity Hub takes over as the main broker for your services, and your current broker removes its entries. We plan this moment with you and your current broker, and check the result in the network catalog together with you. Then remove the old connection from your application.
* **Run alongside:** both connections stay active. Agree with us and your current broker how your users choose a route, for example a second login button or a switch that your service desk uses during a disruption, and test the switch in pre-production.

## What we do for you

* We plan the migration or the parallel setup with you, and agree the steps with your current broker.
* We set up and test every step in pre-production before it reaches production.
* We check after each step that your services appear correctly in the network catalog.
* We stay available during the switch and help you solve problems.

## Related

* [Onboard as a service provider](onboard-as-a-service-provider.md)
* [Publish and manage services](../configure/publish-and-manage-services.md), on how the ServiceUUID keeps authorizations valid
* [Offboard as a service provider](../support/offboard-as-a-service-provider.md), for the reverse direction
