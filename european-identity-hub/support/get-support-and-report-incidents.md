---
description: >-
  This guide explains how you get support, how you report a disruption or a
  security incident, and what we do when something goes wrong.
---

# Get support and report incidents

{% hint style="info" %}
**Who is this for?** Your service desk, your technical administrator and your security officer.
{% endhint %}

## How to reach us

| For | Use | When |
| --- | --- | --- |
| Questions, change requests and disruptions | Support portal: **eid-support@simptel.com** | Working days, 09:00 to 17:00 (Amsterdam time) |
| A calamity or crisis: logins fail for a long time, or a security incident | The 24/7 emergency route in your Agreements and Procedures File | 24 hours a day, 7 days a week |
| Current status, planned maintenance and disruptions | Our public availability page: [simptel.statuspage.io](https://simptel.statuspage.io) | Always |

**Your users contact you, not us.** Users of your service ask your service desk for help. For problems with their eHerkenning login means or their authorizations, refer them to their own eHerkenning provider. Your service desk contacts us when the problem is in the connection with the European Identity Hub.

Every request gets a ticket number. Use it in all follow-up messages.

{% hint style="danger" %}
Never send us a private key, a passphrase, a `.p12` or `.pfx` file, or a copy of an identity document. We never ask for them. If you send one by mistake, tell us straight away so that we can delete it, and replace the affected key.
{% endhint %}

## Our response times

| Activity | Our commitment |
| --- | --- |
| Confirm that we received your request | Within **4 working hours** |
| Answer or solve your request | Within **5 working days** |
| Restore the service after an incident | Within **4 hours** |

These times follow the service levels of the [Electronic Access Services Trust Framework (eTD)](https://afsprakenstelsel.etoegang.nl/). They are set out in the [Service Level Agreement for the European Identity Hub](https://docs.simptel.com/legal/service-level-agreement-european-identity-hub). A signed contract with different service levels is leading.

## Report a disruption

If your users can't log in through the European Identity Hub:

1. Check our **availability page** at [simptel.statuspage.io](https://simptel.statuspage.io). If the disruption is already listed, you don't need to report it again. Follow the updates there.
2. If it isn't listed, open a ticket and include:
   * the ServiceID of the affected service
   * the environment: pre-production or production
   * the date and time the problem started, in Amsterdam time
   * what users see, for example an error message or a screenshot without personal data
   * the request ID of a failed login, if you have it
3. If logins are failing for all users of a production service, also use the 24/7 emergency route.

We confirm your report, investigate, and keep you updated in the ticket until the problem is solved.

## Report a security incident

Report a security incident to us **without undue delay**, for example when:

* you suspect that a private key of your service is lost or exposed
* you see login results that you can't explain, such as logins for an organization that you don't recognize
* your application or server that handles login results is compromised

Do the following:

1. Use the 24/7 emergency route, and confirm in a ticket with the subject _Security incident: \<ServiceID>_.
2. Describe what happened, when you noticed it, and which services and environments are affected.
3. Don't delete logs or other evidence.
4. If a private key may be exposed, start a certificate replacement straight away. See [Renew and replace your certificates](../configure/renew-and-replace-certificates.md).

We handle the incident with you and report it to Logius in the eTD incident management system, as the trust framework requires.

## What we do when something goes wrong

We classify every incident the way the trust framework does:

| Class | What it means |
| --- | --- |
| **Incident** | A disruption that we expect to solve within 4 hours, and that involves only our service |
| **Calamity** | A disruption that lasts longer than 4 hours, involves other participants, causes serious hindrance, affects confidentiality or integrity, or is a reportable data breach |
| **Crisis** | A disruption that lasts longer than 48 hours, involves several participants, seriously affects trust in eHerkenning, or has political consequences |

For every incident that affects the network, we:

* report it to **Logius**, the scheme operator, straight away
* update our **availability page** with the type of disruption, an explanation in plain language, the start time, the expected duration, where to get help, and the end time
* keep the message on the availability page for at least **24 hours** after the service is restored
* inform you in your ticket, and by email to your technical contact if your service is affected

For a calamity or a crisis, we also keep a contact person available 24/7, and we coordinate with Logius and the other participants.

## Personal data breaches

If an incident at our side is a personal data breach that affects your data, we inform you **without undue delay** after we discover it, as agreed in the data processing agreement. You remain responsible for notifying the Dutch Data Protection Authority and your users, where required. We give you the information you need for that.

## Planned maintenance

We plan maintenance inside the maintenance windows of the trust framework, when as few users as possible are affected:

* Monday to Saturday, 00:00 to 06:00
* Saturday to Sunday, 20:00 to 06:00

If maintenance affects your service, we announce it at least **two weeks in advance** on our availability page, by email and in the eTD incident management system. Emergency maintenance is announced at least 24 hours in advance, or as soon as possible when an immediate risk requires it.

## Related

* [Service levels](service-levels.md)
* [Security, privacy and compliance](security-privacy-and-compliance.md)
