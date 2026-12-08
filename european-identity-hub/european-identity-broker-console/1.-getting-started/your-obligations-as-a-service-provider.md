---
description: >-
  This page lists what the trust framework expects from you as a service
  provider, and what you can expect from us as your broker.
---

# Your obligations as a service provider

{% hint style="info" %}
**Who is this for?** The contract owner and the person who signs the self-declaration.
{% endhint %}

When you connect your service to eHerkenning or European login, you join the Electronic Access Services Trust Framework (_Afsprakenstelsel Elektronische Toegangsdiensten_, eTD) as a service provider (_dienstverlener_). The trust framework sets rules for you and for us. This page summarizes them. Your signed agreement and the trust framework itself are leading.

## What you commit to

| Obligation | What it means in practice |
| --- | --- |
| **Sign the self-declaration** | You declare that you meet the obligations of the trust framework. We keep the signed declaration and show it to the supervisor on request. |
| **Choose the right level of assurance** | You choose the level for each service based on a risk analysis. The [Regelhulp Betrouwbaarheidsniveaus](https://www.logius.nl/domeinen/toegang/regelhulp-betrouwbaarheidsniveaus) helps public organizations choose. |
| **Request only the data you need** | You request an attribute only if your service needs it, with a clear purpose. |
| **Use the BSN only if you may** | You request the citizen service number (BSN) only if your organization is on the BSN authorization list. Logius keeps this list; you get on it after the Rijksdienst voor Identiteitsgegevens (RvIG) has confirmed that you may use the BSN. |
| **Describe your services correctly** | Your service names and descriptions are correct and understandable, because administrators use them to grant authorizations. |
| **Keep your certificates valid** | You renew your certificates before they expire and keep your private keys safe. |
| **Check every login result** | Your application checks the signature, audience and validity of every login result before it gives access. |
| **Report incidents and changes** | You report security incidents to us without undue delay, and tell us about changes to your organization, contacts or services. |
| **Follow the brand rules** | You use the eHerkenning and eIDAS names and logos only as described in the communication guidelines of the trust framework. |
| **Cooperate with the supervisor** | You cooperate when Logius or the supervisor asks for information. |

## What we commit to

| As your broker, we | See |
| --- | --- |
| Test your connection against all specifications of the trust framework before you go live | [Connect your application](../3.-services/connect-your-application.md) |
| Check that the name and OIN in the service catalog match your PKIoverheid certificate | [Publish and manage your services](../3.-services/publish-and-manage-services.md) |
| Publish your service changes within 2 working days of receiving complete information | [Publish and manage your services](../3.-services/publish-and-manage-services.md) |
| Connect only admitted authentication services and authorization registers | |
| Pass attributes on exactly as we receive them, encrypted for your service | [Request additional attributes](../2.-logging-in/request-additional-attributes.md) |
| Meet the service levels in your Service Level Agreement | [Service levels](../6.-support-and-service/service-levels.md) |
| Act as your central point of contact, also during calamities and security incidents | [Get support and report incidents](../6.-support-and-service/get-support-and-report-incidents.md) |
| Give you at least 60 calendar days notice if we stop as a broker without a successor | [Offboard as a service provider](../5.-leaving/offboard-as-a-service-provider.md) |

## If you no longer meet the obligations

If we have reason to believe that you no longer meet your obligations, the trust framework requires us to report this to the supervisor straight away. If there is an acute danger to the network, we can suspend your service. See [If we suspend your service](../5.-leaving/offboard-as-a-service-provider.md#if-we-suspend-your-service).
