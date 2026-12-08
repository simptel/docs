# Request additional attributes

This guide explains how to receive more information about the user or the organization they represent when they log in, for example a name, an email address or a VAT number. It covers both **eHerkenning** and **European login (eIDAS)**.

{% hint style="info" %}
**Who is this for?** Service owners, privacy officers and technical administrators of services that need more than the identifier of the user or organization.
{% endhint %}

You request every attribute change manually through a ticket. We make the change in the service catalog and in your setup for you.

## eHerkenning and European login are requested separately

|                                         | eHerkenning                                                                                                                          | European login (eIDAS)                                                             |
| --------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------- |
| **Who supplies the data**               | Dutch authentication services (data about the person) and authorization registers (data about the organization)                      | Only the user's own country, through the Dutch eIDAS connection                    |
| **Which attributes you can request**    | Attributes in the [attribute catalog](https://afsprakenstelsel.etoegang.nl/Startpagina/as/attribuutcatalogus) of the trust framework | Only attributes in the attribute catalog that list **eIDAS** as a permitted source |
| **Is data from Dutch registers added?** | Not applicable                                                                                                                        | Never                                                                              |

An attribute you receive with eHerkenning is **not** automatically available with European login. Request each one separately, and mention in your ticket which login option it is for.

## Three things to know before you request

1. **A request doesn't guarantee delivery.** An attribute is only delivered if the supplier holds the data. Some users can't supply an attribute you request. With European login, optional data differs per country and per login means.
2. **The user must give consent.** With eHerkenning, attributes are only delivered with the user's consent, for each attribute separately.
3. **We pass on what we receive.** The European Identity Hub forwards attributes exactly as received. We can't add or change data, and we can't make a supplier or country send optional data. Attributes are encrypted for your service, so we can't read them.

## Choose your attributes

Use the exact names from the [attribute catalog](https://afsprakenstelsel.etoegang.nl/Startpagina/as/attribuutcatalogus). Always check the current catalog before you send a request, because names include a version number.

### eHerkenning

| About                                                            | Supplied by            | Examples                                                      |
| ---------------------------------------------------------------- | ---------------------- | ------------------------------------------------------------- |
| The person who logs in                                           | Authentication service | First name, initials, family name, date of birth, 18 or older |
| The person who logs in, entered by the user and **not verified** | Authentication service | Email address, mobile phone number                            |
| The represented organization                                     | Authorization register | Company name, VAT number, EORI number, LEI                    |

For example, the attribute _18 or older_ is `urn:etoegang:1.9:attribute:18OrOlder`, and the company name is `urn:etoegang:1.11:attribute-represented:CompanyName`.

Don't request the company name of an intermediary organization. It is delivered automatically when a user logs in with a chain authorization.

### European login

| About                        | Examples                                                                      |
| ---------------------------- | ----------------------------------------------------------------------------- |
| The represented organization | Company name, registration number in the business register of its own country |

The identifier of the organization is not an attribute. You receive it automatically. See <a href="../implementation/connect-your-own-saml-application.md" target="_blank">Connect your application</a>.

Names can arrive in their original script, for example Greek or Cyrillic. Your application must store and display them correctly.

{% hint style="success" %}
**Request as little as possible.** Only request data your service can't work without. For example, if you only need to know whether a user is an adult, request _18 or older_ instead of _date of birth_.
{% endhint %}

## Required or optional

| Setting                | If the attribute isn't delivered, or the user refuses consent                                        | When to use it                                                       |
| ---------------------- | ---------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| **Optional** (default) | The login continues without the attribute. Your application must handle this.                        | In almost all cases                                                  |
| **Required**           | The login stops. With eHerkenning, the user sees an error and can choose another provider or cancel. | Only if your service can't be delivered at all without the attribute |

{% hint style="warning" %}
A required attribute blocks every user whose supplier doesn't hold the data. With European login, if a country never sends an attribute you marked as required, **no user from that country can log in**. When in doubt, choose optional.
{% endhint %}

## Before you begin

Make sure that:

* Your service is published. For European login, it must also be enabled for European login and must not be a portal service. See <a href="../implementation/connect-your-own-saml-application.md" target="_blank">Connect your application</a>.
* We have registered a PKIoverheid **encryption certificate** for your service. Attributes are encrypted for this certificate.
* Your **privacy officer** has approved the purpose, legal basis and retention period of each attribute. For European login, remember that the data concerns residents of other countries. Under the GDPR, you are responsible for purpose limitation, data minimization and informing users.
* Your **privacy statement** is published at your service's privacy policy URL and names each attribute and its purpose.
* The person who opens the ticket is an authorized contact from onboarding.

## What you need to provide for each attribute

| Information                     | Rules                                                                                                                                                                                  | Example                                                                                                    |
| ------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| **ServiceID**                   | The service that requests the attribute                                                                                                                                                | `urn:etoegang:DV:00000001123456789000:services:1`                                                          |
| **Login option**                | eHerkenning or European login                                                                                                                                                          | eHerkenning                                                                                                |
| **Attribute name**              | Exact name from the attribute catalog, including the version                                                                                                                           | `urn:etoegang:1.9:attribute:18OrOlder`                                                                     |
| **Required or optional**        | A required attribute needs a written explanation                                                                                                                                       | Optional                                                                                                   |
| **Purpose statement**           | Why you need the attribute. Users see this text. Dutch required, plus English if your service is offered in English. Maximum 1,024 characters. Specific to this attribute and service. | "We check that you are 18 or older, because only adults may apply for this permit." (with the Dutch text alongside) |
| **Legal basis**                 | Your basis under the GDPR, naming the article and, for a legal obligation or public task, the law                                                                                      | "Public task; Example Permit Act, Article 4"                                                               |
| **Data minimization**           | Why a weaker attribute, or no attribute, isn't enough                                                                                                                                  | "Age category is enough; date of birth is not requested."                                                  |
| **Retention**                   | How long you keep the value                                                                                                                                                            | "Not stored; used during the session only"                                                                 |
| **Privacy policy URL**          | Must work and mention the attribute                                                                                                                                                    | `https://service.example.nl/privacy`                                                                       |
| **If the attribute is missing** | What your application does when an optional attribute isn't delivered                                                                                                                  | "The user is asked to enter the information."                                                              |
| **Index**                       | The index of the login request that asks for the attribute                                                                                                                             | 1                                                                                                          |

{% hint style="info" %}
A general purpose such as "for our administration" is not accepted. Write a purpose statement that is specific to the attribute and the service.
{% endhint %}

Never include real data of real people in your ticket.

## Steps

1. **Choose your attributes** and fill in the table above.
2. **Get your privacy officer's approval** and update your privacy statement.
3. **Prepare your application:**
   * List the attributes in the `AttributeConsumingService` of your metadata, with the same names and the same required/optional setting as in your request.
   * Make sure your application can decrypt attributes with each active encryption certificate.
   * Make sure your application continues when an optional attribute is missing.
   * For European login, use a separate index for the European login button that lists only the European login attributes.
4. **Open a ticket** with the subject _Additional attributes: \<ServiceID>_.
5. **We review your request.** We check that each attribute exists in the current catalog (with eIDAS as a source, for European login), that it has a specific purpose statement, a legal basis and a data minimization statement, that your privacy policy URL works and mentions it, that a required setting is explained, and that an encryption certificate is registered. You receive _accepted_, questions, or a rejection with reasons.
6. **We set up pre-production** and publish the change to the test network catalog.
7. **Run the tests** below and attach your results.
8. **Approve production** in writing in your ticket.
9. **We publish to production** and confirm the publication time.
10. **Check the network catalog.** Search for your ServiceID and check that each attribute appears with its purpose statement. Then switch on the new behavior in your production application.

{% hint style="info" %}
We check that your explanation is present and consistent. We don't decide on your behalf whether the processing is lawful. That remains your responsibility.
{% endhint %}

### Why the catalog change must come first

An attribute that is in your metadata but not declared in the service catalog is not delivered, and can make the login fail. Always wait until we confirm the catalog change before you rely on a new attribute.

## Test in pre-production

| # | Test                                                                    | Expected result                                                              |
| - | ----------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| 1 | Login where the supplier holds the attribute and the user gives consent | Attribute present, decrypts, correct format                                  |
| 2 | Optional attribute that the supplier doesn't hold                       | Login works, attribute missing, your fallback runs                           |
| 3 | Optional attribute, user refuses consent (eHerkenning)                  | Login works, attribute missing                                               |
| 4 | Required attribute that can't be delivered                              | Login doesn't complete, your application shows that the user isn't logged in |
| 5 | Login through an index without attributes (if you use one)              | No extra attributes in the result                                            |
| 6 | Two active encryption certificates                                      | Attribute decrypts with each certificate                                     |
| 7 | Attribute not requested                                                 | Not present in the result                                                    |
| 8 | Name in a non-Latin script (European login)                             | Stored and displayed correctly                                               |
| 9 | eHerkenning login on a service that also offers European login          | eHerkenning attributes unchanged                                             |

We tell you in our pre-production confirmation which test means deliver which attributes.

## Common reasons for rejection

| Situation                                                             | What you do                                              |
| --------------------------------------------------------------------- | -------------------------------------------------------- |
| Attribute name not in the catalog, or wrong version                   | Correct the name                                         |
| For European login: the attribute doesn't list eIDAS as a source      | Remove it. It can't be delivered through European login. |
| Purpose statement missing or too general                              | Write a specific purpose                                 |
| Required without explanation                                          | Make it optional, or explain why it's needed             |
| No privacy policy URL, or the statement doesn't mention the attribute | Update your privacy statement                            |

An attribute that is missing for some users in production is normal for optional attributes. Apply your fallback. Only report it to us if no supplier delivers it at all.

## Stop using an attribute

Ask us to remove an attribute as soon as you no longer need it. To avoid failed logins, do this in the following order:

1. Change your application so that it no longer depends on the attribute.
2. Open a ticket with the subject _Withdraw attribute: \<ServiceID>_ and name the attribute.
3. We remove it, in pre-production first and then in production.
4. Update your privacy statement and delete stored values according to your retention rules.

Removing an attribute doesn't change your ServiceUUID, doesn't affect users' authorizations, and doesn't switch off European login.

If a new attribute causes failed logins, ask us to make it optional or to remove it. In the meantime, send logins through an index without that attribute, if you have one. For European login, hiding the European login button is the fastest measure under your own control.

## Attributes that don't exist yet

You can only request attributes that are in the attribute catalog. New attributes are added through the change process of the trust framework, not through this guide. If you need one, describe your need in a ticket and we will discuss the options with you.

When a new version of the attribute catalog is published, we tell you if it affects an attribute you use.

## Records to keep

Keep the attribute table, your privacy officer's approval, the version of your privacy statement, your test results and our confirmations.

## Next steps

* [Test your connection and go live](../implementation/test-and-go-live.md)
* [Enable European login](enable-european-login.md)
