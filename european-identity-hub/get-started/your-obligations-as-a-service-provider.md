---
description: >-
  This page lists what the trust framework expects from you as a service
  provider, and what you can expect from us as your broker.
---

# Your obligations as a service provider

{% hint style="info" %}
**Who is this for?** The contract owner and the person who signs the self-declaration.
{% endhint %}

When you connect your service to eHerkenning or European login, you join the [Electronic Access Services Trust Framework (eTD)](https://afsprakenstelsel.etoegang.nl/) as a service provider. The most recent version of the trust framework is always published at [afsprakenstelsel.etoegang.nl](https://afsprakenstelsel.etoegang.nl/). The trust framework sets rules for you and for us. This page summarizes them. Your signed agreement and the trust framework itself are leading.

## What you commit to

| Obligation | What it means in practice |
| --- | --- |
| **Sign the self-declaration** | You declare that you meet the obligations of the trust framework. We keep the signed declaration and show it to the supervisor on request. |
| **Choose the right level of assurance** | You choose the level for each service based on a risk analysis. The [assurance level decision aid of Logius](https://www.logius.nl/domeinen/toegang/regelhulp-betrouwbaarheidsniveaus) helps public organizations choose. |
| **Request only the data you need** | You request an attribute only if your service needs it, with a clear purpose. |
| **Use the BSN only if you may** | You request the citizen service number (BSN) only if your organization is on the BSN authorization list. Logius keeps this list; you get on it after the National Office for Identity Data (RvIG) has confirmed that you may use the BSN. |
| **Describe your services correctly** | Your service names and descriptions are correct and understandable, because administrators use them to grant authorizations. |
| **Keep your certificates valid** | You renew your certificates before they expire and keep your private keys safe. |
| **Check every login result** | Your application checks the signature, audience and validity of every login result before it gives access. |
| **Report incidents and changes** | You report security incidents to us without undue delay, and tell us about changes to your organization, contacts or services. |
| **Follow the brand rules** | You use the eHerkenning and eIDAS names and logos only as described in the communication guidelines of the trust framework. |
| **Cooperate with the supervisor** | You cooperate when Logius or the supervisor asks for information. |

## Keep your self-declaration current

Your self-declaration must always reflect your current situation. We ask you for a new signed self-declaration:

* every year in January;
* when your organization changes, for example its legal entity, name, OIN or the person who signs for it;
* when you add or change services or levels of assurance, or change how you meet your obligations.

Use the most recent template of the trust framework, which we link to in our request, and return it by the date in the request. If it has not arrived by then, we send you a reminder and then a formal notice with a final date. If you miss that final date, the trust framework requires us to report this to the supervisor.

## What we commit to

| As your broker, we | See |
| --- | --- |
| Test your connection against all specifications of the trust framework before you go live | [Connect your application](../implementation/connect-your-own-saml-application.md) |
| Check that the name and OIN in the service catalog match your PKIoverheid certificate | [Publish and manage your services](../configure/publish-and-manage-services.md) |
| Publish your service changes within 2 working days of receiving complete information | [Publish and manage your services](../configure/publish-and-manage-services.md) |
| Connect only admitted authentication services and authorization registers | |
| Pass attributes on exactly as we receive them, encrypted for your service | [Request additional attributes](../configure/request-additional-attributes.md) |
| Meet the service levels in your Service Level Agreement | [Service levels](../support/service-levels.md) and the [Service Level Agreement for the European Identity Hub](https://docs.simptel.com/legal/service-level-agreement-european-identity-hub) |
| Act as your central point of contact, also during calamities and security incidents | [Get support and report incidents](../support/get-support-and-report-incidents.md) |
| Give you at least 60 calendar days notice if we stop as a broker without a successor | [Offboard as a service provider](../support/offboard-as-a-service-provider.md) |

## If you no longer meet the obligations

If we have reason to believe that you no longer meet your obligations, the trust framework requires us to report this to the supervisor straight away. If there is an acute danger to the network, we can suspend your service. See [If we suspend your service](../support/offboard-as-a-service-provider.md#if-we-suspend-your-service).

## Next steps

* [Onboard as a service provider](onboard-as-a-service-provider.md)
* [Check your verification status](check-your-verification-status.md)
