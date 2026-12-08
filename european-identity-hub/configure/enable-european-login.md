---
description: >-
  How to add European login (eIDAS) to an existing eHerkenning service, so that
  users from other EU and EEA countries can log in.
---

# Enable European login

European login lets users from other EU and EEA countries log in to your service with a login means from their own country. It runs through the same connection, through the Dutch eIDAS connection, which the trust framework calls the eIDAS message service.

## Check whether European login applies to you

| Question                             | Rule                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| ------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Must you offer it?**               | Organizations with a public task are generally required to accept European login means. According to [eherkenning.nl](https://www.eherkenning.nl/en/service-providers/clients-in-europe-eidas), this applies when Dutch users can log in to your service with DigiD Substantial or eHerkenning EH3 or EH4, and the same page states that services at a lower level must also offer it. Ask your legal adviser to confirm your position. |
| **Can your service be enabled?**     | The service must have the settings **eIDAS inbound** and **public domain**. Public domain is only available to administrative bodies under Article 1:1 of the General Administrative Law Act (Awb).                                                                                                                                                                                                                                   |
| **Do you need a second connection?** | No. European login uses the same connection as eHerkenning.                                                                                                                                                                                                                                                                                                                                                                             |

{% hint style="info" %}
**Currently available for organizations.** Through the European Identity Hub, European login is currently available for users who log in **on behalf of an organization** (legal persons). If you also need to serve individuals (natural persons), tell us in your request so that we can discuss the options with you.
{% endhint %}

## What changes for your service

1. **Your service keeps its identifiers.** We add the eIDAS settings to your existing catalog entry. Your ServiceID, ServiceUUID and existing eHerkenning authorizations stay the same.
2. **You show a separate button.** Your login page must have a separate button for European login, next to your eHerkenning button.
3. **No country list on your website.** Only the eIDAS connection shows the country selection. You must not show your own.
4. **No remembered choice.** The choice of European login is not stored for next time.
5. **No portal services.** European login doesn't work for portal services.
6. **Websites only.** European login works for web services, not for native apps.

## The European login button

* Show the button **separately** from your eHerkenning button.
* Place the **EU flag next to** the button. The flag itself must not be the button.
* The button starts a login in which the eIDAS connection is preselected. We send you the identifier to use for this in your ticket.
* Use the logos, standard texts and key messages from the official **eIDAS communication toolkit** in all communication about European login. We give you the toolkit.
* Don't add your own statements about eIDAS during the login process.
* Follow the [eIDAS communication guidelines of the trust framework](https://afsprakenstelsel.etoegang.nl/Startpagina/as/richtlijnen-communicatie-eidas).

## Level of assurance

The level registered for your service determines the level the European login means must have:

| Your service's level | Required eIDAS level |
| -------------------- | -------------------- |
| EH2+                 | Low                  |
| EH3                  | Substantial          |
| EH4                  | High                 |

You can't set a different level for European users on the same service. A different level requires a new service.

## What you receive

For a user who logs in on behalf of an organization from another country, you receive:

* the identifier of the represented organization: `urn:etoegang:1.11:EntityConcernedID:eIDASLegalIdentifier`
* **two linked assertions**: one for the login and one for the authorization to represent the organization

Your application must process both assertions. The identifier is encrypted for your encryption certificate. To receive extra data, such as the organization name, see <a href="request-additional-attributes.md" target="_blank">Request additional attributes</a>.

## Request European login

1. **Decide whether European login applies to you**, and record the legal basis on which you are an administrative body.
2. **Prepare your application** to process two assertions, link identifiers to accounts, and continue when an optional attribute is missing.
3. **Add the European login button** to your pre-production login page.
4. **Open a ticket** with the subject _Enable European login (eIDAS): \<ServiceID>_ and include:

| Information                                                       | Example                                                                                                                    |
| ----------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| Organization and OIN                                              | Example Municipality, `00000001123456789000`                                                                                 |
| ServiceID                                                         | `urn:etoegang:DV:00000001123456789000:services:1`                                                                          |
| Legal basis for public domain                                     | "Municipality; administrative body under Article 1:1 Awb"                                                                  |
| User types                                                        | Organizations (legal persons)                                                                                              |
| Accepted identifiers, in order of preference                      | `eIDASLegalIdentifier`                                                                                                     |
| Additional attributes                                             | None, or see <a href="request-additional-attributes.md" target="_blank">Request additional attributes</a> |
| Pre-production login page address, so that we can view the button | `https://acc.service.example.nl/login`                                                                                     |
| Screenshot of the login page                                      | Attached                                                                                                                   |
| Planned production date                                           | March 1, 2027                                                                                                              |

5. **We review your request**, set it up in pre-production and confirm the details for the test network.
6. **Run the tests** in [Test your connection and go live](../implementation/test-and-go-live.md), then **approve production** in writing.
7. **We set up production.** After the publication stages, check that your ServiceID shows the eIDAS settings in the network catalog. Then publish the button and your user communication.

{% hint style="warning" %}
Don't show the European login button in production before we confirm activation. Without the eIDAS setting, the login fails.
{% endhint %}

Tell users which services accept European login, which level is required, and which alternative channel they can use if their country or login means isn't available.

## What is outside our control

Which countries and login means are available, the screens shown by the eIDAS connection and by the user's own country, the data a country sends, and the availability of foreign systems are not controlled by Simptel or by you. We pass on the result without changes.

## Related

* [About European login](../overview/about-european-login.md)
* [Test your connection and go live](../implementation/test-and-go-live.md)
