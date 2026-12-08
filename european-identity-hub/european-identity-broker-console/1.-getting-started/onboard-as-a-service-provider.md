---
description: >-
  This guide explains how your organization becomes a Simptel customer, from
  your first request to your first service in production.
---

# Onboard as a Service Provider

{% hint style="info" %}
**Who is this for?** The contract owner, the person who signs for your organization, and your technical administrator.
{% endhint %}

## Before you begin

Make sure that:

* Your organization is registered with the Dutch Chamber of Commerce (_KvK_), or is a public body listed in the _Register van Overheidsorganisaties_.
* Your organization has an **Organization Identification Number (OIN)**. If you don't have one, request it from [Logius](https://www.logius.nl/onze-dienstverlening/toegang/organisatie-identificatienummer/aanvragen-wijzigen) first.
* You know who may sign for your organization: a statutory director, or someone with a written power of attorney.
* You have a technical administrator who can create keys and run connection tests.

## What we check

Before we activate your service, we check four things. All four must pass.

1. Your **OIN** is valid and belongs to your organization.
2. The person who signs is **authorized to act** for your organization.
3. Your signed **self-declaration** is complete and valid.
4. Your **PKIoverheid certificate** is valid and belongs to your organization.

These checks are about your organization, not about your users. We never ask for copies of passports or identity cards.

{% hint style="danger" %}
Do not send copies of identity documents. If you send one by mistake, tell us straight away in your ticket so that we can delete it.
{% endhint %}

## What you need to provide

| Information           | What it is                                                                                           | Example                   |
| --------------------- | ---------------------------------------------------------------------------------------------------- | ------------------------- |
| **Legal name**        | The name of your organization exactly as registered                                                  | Example B.V.              |
| **Trade name**        | The name you use towards users, if different                                                         | Example Services          |
| **KvK number**        | Your Chamber of Commerce number (8 digits)                                                           | 12345678                  |
| **OIN**               | Your Organization Identification Number (20 digits)                                                  | `00000001123456789000`    |
| **Display name**      | The name users see when they log in. Dutch is required, English is optional. Maximum 64 characters.  | Voorbeeld Gemeente        |
| **Organization URL**  | Your public website (HTTPS)                                                                          | `https://www.example.nl`  |
| **Signatory**         | Name and role of the person who signs                                                                | A. Voorbeeld, director    |
| **Contact person**    | Name, job title, email address and phone number                                                      | Service desk lead         |
| **Technical contact** | A shared team mailbox and phone number for incidents and certificate notices, not a personal address | `beheer@example.nl`       |
| **Intended service**  | What the service does, who logs in, and the level of assurance you need                              | "Apply for a permit", EH3 |

All values are examples. Check that no value is a placeholder before you send your request.

## Onboarding steps

{% hint style="info" %}
Send every request through the **support portal**. Send signed documents **only** through the **secure document channel**. Do not send signed documents by ordinary email unless we have confirmed that route to you in writing.
{% endhint %}

### Step 1: Send your onboarding request

Open a ticket with the information listed above. We confirm receipt and give you a ticket number. Use this ticket for the rest of the process.

### Step 2: Tell us about your service

We ask you what your service does, who logs in (for example organizations, intermediaries, or users from other EU countries), which level of assurance you need and why, and which data you want to receive about the user.

We check that your service fits the eHerkenning trust framework and what the eID Hub supports. You receive one of two answers: we can proceed, or we can't, with the reasons.

{% hint style="warning" %}
Services that require the citizen service number (BSN) are currently not supported.
{% endhint %}

### Step 3: Confirm your organization and OIN

We compare your legal name, KvK number and OIN with the Trade Register and the [Logius OIN register](https://oinregister.logius.nl/). If something doesn't match, we tell you what differs.

{% hint style="info" %}
If your certificate provider derived your OIN from your KvK number, it may not appear in the public OIN register. In that case we check it manually. It is not a reason for rejection.
{% endhint %}

### Step 4: Show who may sign for your organization

Tell us who will sign and in which role.

* **Private organization:** we check the Trade Register for your statutory directors. If your directors may only sign jointly, all required directors must sign. If your director is a legal entity, name the person who represents it.
* **Public body:** send the decision that gives the signatory a mandate or power of attorney for this type of agreement, or have your statutory representative sign.
* **Someone with a power of attorney:** attach a copy of the power of attorney, signed by your statutory representative(s).

We confirm in your ticket that the named person may sign.

### Step 5: Sign the service agreement

You receive our service agreement. It includes the terms of use for service providers set by the trust framework (_Gebruiksvoorwaarden voor de Dienstverlener_). The person confirmed in step 4 signs it. You receive a countersigned copy.

### Step 6: Sign and send the self-declaration

The trust framework requires every service provider to sign a **service provider self-declaration** (_zelfverklaring dienstverlener_). See [How to sign the self-declaration](onboard-as-a-service-provider.md#how-to-sign-the-self-declaration) below.

### Step 7: Send your public certificate

Order your PKIoverheid certificates and send us the **public** certificate only. See <a href="../4.-certificates/request-a-pkioverheid-certificate.md" target="_blank">Request a PKIoverheid certificate</a>. We check the certificate and tell you whether it is accepted.

### Step 8: Set up and test in pre-production

1. Send us the details of your service. See <a href="../3.-services/publish-and-manage-services.md" target="_blank">Publish and manage your services</a>.
2. We set up your service in pre-production.
3. Connect your application and run the tests. See <a href="../3.-services/connect-your-application.md" target="_blank">Connect your application</a>.

### Step 9: Request production

When all tests have passed, confirm this in your ticket and confirm that your production details are final. We review your complete file: agreement, self-declaration, certificate, service details and test results. If nothing is missing, you receive the decision _approved for production_.

### Step 10: Confirm your first production login

We set up production and publish your service. You log in once with a real user and confirm the result in your ticket. You then receive an activation notice and the contact details for day-to-day operations.

## How to sign the self-declaration

* **Use our template without changes.** We send you the current template of the trust framework. It asks for your legal name, trade name, KvK number, a contact person, and the date, place, name and signature of the signatory.
* **Read the declarations before you sign.** The template contains six declarations, including responsibility for your metadata and service catalog data and for the security of the systems behind your service. By signing, you declare that you can show that you comply.
* **Who signs:** your statutory director, or someone with a power of attorney. A power of attorney must be attached.
* **How to sign:** you can sign the PDF digitally. If you sign on paper, initial every page and send a scan.
* **How to send it:** through the secure document channel only. Don't upload it in the Service Provider Console. We add it to your file for you.
* **When to sign again:** after a change to your legal entity, such as a merger, takeover or split. Tell us about such changes **before** they take effect.

{% hint style="info" %}
The trust framework requires us to keep your self-declaration and show it to the supervisor, the Dutch Authority for Digital Infrastructure (_Rijksinspectie Digitale Infrastructuur_, RDI), on request. If we have doubts about your compliance, we must report this to the supervisor.
{% endhint %}

## Decisions you can receive

You receive a written message in your ticket at every decision. It states the decision, the reason and what you need to do next.

| Decision                        | What it means                                                                                                                       | What you do                                                                                                       |
| ------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| **Missing information**         | Your request is incomplete. Nothing has been assessed yet.                                                                          | Send the missing items in the same ticket.                                                                        |
| **Correction needed**           | An item was checked and can be fixed, for example an unsigned page or a certificate with the wrong purpose.                         | Correct and resend only that item.                                                                                |
| **Rejected**                    | Onboarding stops. You receive the reasons in writing.                                                                               | Ask for a review in your ticket, or send a new request after you have fixed the cause.                            |
| **Approved for pre-production** | Your organization, signatory and self-declaration are approved and a valid certificate is on file.                                  | Start setting up your service and connection.                                                                     |
| **Approved for production**     | All checks, the agreement and positive test results are on file.                                                                    | Request activation.                                                                                               |
| **Suspended**                   | Your service is stopped temporarily, for example after a security incident, an expired certificate or a decision of the supervisor. | Follow the instructions in the notice. Your service resumes only after our written confirmation.                  |
| **Revalidation requested**      | We ask you to confirm data or sign again, for example after a change of signatory or legal entity.                                  | Send the requested documents before the date in the notice.                                                       |
| **Terminated**                  | Your service ends and your entries are removed from the service catalog.                                                            | See <a href="../5.-leaving/offboard-as-a-service-provider.md" target="_blank">Offboard as a service provider</a>. |

## Common reasons for rejection

* The OIN, KvK number and legal name don't belong to the same organization.
* The signatory is not a statutory director and no power of attorney is attached, or a required second signature is missing.
* The text of the self-declaration was changed, or fields are empty.
* The certificate is not a PKIoverheid certificate, has expired or been revoked, or names another organization.
* The service doesn't fit the trust framework, or needs a feature that the eID Hub doesn't offer.
* A URL or name is a placeholder.

## If something goes wrong

* **You can't provide an item:** say so in your ticket. Your request waits until you provide it.
* **You disagree with a decision:** ask for a review in your ticket.
* **You sent something by mistake**, such as an identity document or a private key: tell us straight away in your ticket. For a private key, also follow <a href="../4.-certificates/renew-and-replace-certificates.md#emergency-replacement-after-a-key-is-exposed" target="_blank">Emergency replacement</a>.
* **You suspect that data you received through eHerkenning is incorrect or misused:** report it to us straight away. The terms of use require this.

## Change your organization details

After onboarding, you can't edit your organization details yourself. Request each change manually and we make it for you.

1. Open a ticket with the subject _Change organization details — \<organization>_.
2. List each field you want to change, with the current value and the new value. For example: display name, organization URL, contact person or technical contact.
3. We check the request and make the change in pre-production first, then in production.
4. We confirm the change in your ticket.

Keep in mind:

* **Legal name, KvK number or OIN:** these changes usually mean a change to your legal entity. Tell us **before** the change takes effect. You may need to sign a new self-declaration.
* **Signatory:** send proof of the new person's authority, as in [step 4](onboard-as-a-service-provider.md#step-4-show-who-may-sign-for-your-organization).
* **Display name:** this is shown to users in the service catalog, so the change goes through the normal publication stages. See <a href="../../#how-changes-reach-the-eherkenning-network" target="_blank">How changes reach the network</a>.

## Withdrawing your request

Before activation, you can withdraw your request at any time in your ticket. We then remove your pre-production setup and your organization from the Service Provider Console. After activation, follow <a href="../5.-leaving/offboard-as-a-service-provider.md" target="_blank">Offboard as a service provider</a>. A withdrawn or rejected request doesn't stop you from applying again later.

## Records to keep

Keep your own copy of everything you sign: the agreement, the self-declaration and any power of attorney. We keep your onboarding file, including the checks, the signed documents and the test results, because the trust framework requires it.
