# Publish and manage services

This guide explains how to get your services listed in the eHerkenning **service catalog**, so that users can get an authorization for them and log in. It covers your first service, adding more services, and changing or removing services later.

{% hint style="info" %}
**Who is this for?** Service owners and technical administrators.
{% endhint %}

You request every service change manually: you send us the details in a ticket, and we create, check and publish the catalog entry for you. You don't register or edit services in the Service Provider Console yourself.

## How a catalog entry works

Each service has its own entry. You provide the content. We assign the identifiers.

| Part                   | What it describes                                                                                          | Identifier                        |
| ---------------------- | ---------------------------------------------------------------------------------------------------------- | --------------------------------- |
| **Service provider**   | Your organization                                                                                          | Your OIN                          |
| **Service definition** | _What_ the service is: name, description, level of assurance, who may be represented, requested attributes | ServiceUUID                       |
| **Service instance**   | _How_ the service runs: web addresses, encryption certificate, settings                                    | ServiceID and its own ServiceUUID |

| Identifier      | What it is                                                                                                                                |
| --------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| **ServiceID**   | Identifies the service within your organization, in the format `urn:etoegang:DV:<your OIN>:services:<number>`. The number is 1 or higher. |
| **ServiceUUID** | Identifies the service in the whole eHerkenning network. Authorizations are registered against this identifier.                           |

{% hint style="warning" %}
**Authorizations follow the ServiceUUID.** If a service gets a new ServiceUUID, authorizations that users had for the old one don't carry over. That's why identifiers never change after publication.
{% endhint %}

Because each service has its own entry, you set the level of assurance, the requested attributes and the web addresses **per service**. Users also need a separate authorization for each service they use.

## Plan your services

Register a separate service when:

* part of your offering needs a different level of assurance, or
* users need a different authorization for a task, for example to apply for a permit but not to change it.

{% hint style="success" %}
Each extra service means an extra authorization for your users. Only split a service when the level of assurance or the permissions really differ.
{% endhint %}

### Things you can't change later

Decide these carefully before you publish:

* **Level of assurance.** An existing service can't move to another level. A different level means a new service with new identifiers, and users need new authorizations.
* **Portal setting.** A portal service lets users log in once and see all your services they are authorized for. This setting can't be switched on or off later. Request a portal only as a new service. Portal services can't be used with European login.
* **Identifiers.** ServiceID and ServiceUUID stay the same after publication.

Tell us **before** you plan to change the purpose, scope or level of assurance of a service, move it under a portal, or change your legal entity. The terms of use require this.

## Before you begin

Make sure that:

* Your onboarding has reached _approved for pre-production_. See <a href="../get-started/onboard-as-a-service-provider.md" target="_blank">Onboard as a service provider</a>.
* We have accepted your PKIoverheid encryption certificate. See <a href="request-a-pkioverheid-certificate.md" target="_blank">Request a PKIoverheid certificate</a>.
* You have chosen the level of assurance based on a risk analysis. You declared this in your self-declaration.
* The person who opens the ticket is an authorized contact from onboarding.

## What you need to provide for each service

| Information                 | What it is                                                                                                          | Rules                                                                                                                                            | Example                                                                    |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------- |
| **Service name**            | The name users and authorization administrators see                                                                 | Dutch required, English optional. Maximum 64 characters.                                                                                         | Apply for a permit (with the Dutch name alongside)                                  |
| **Description**             | What an authorization for this service allows                                                                       | Dutch required, English optional. Maximum 1,024 characters. An administrator must be able to use it to decide whether to grant an authorization. | "Apply for and view environmental permits on behalf of your organization." |
| **Purpose**                 | Why users log in and what the service does                                                                          | Matches the description and the level of assurance                                                                                               | Permit applications by companies                                           |
| **Level of assurance**      | EH2+, EH3 or EH4                                                                                                    | Based on your risk analysis. Can't be changed later.                                                                                             | EH3                                                                        |
| **Who may be represented**  | The identifiers the represented organization may have                                                               | Currently supported: Chamber of Commerce number and RSIN                                                                                                         | Chamber of Commerce number                                                                 |
| **Restriction to a branch** | Whether an authorization may be limited to one branch                                                               | Only the branch number is allowed                                                                                           | None                                                                       |
| **Requested attributes**    | Extra data you want about the user                                                                                  | See <a href="request-additional-attributes.md" target="_blank">Request additional attributes</a>                                | None                                                                       |
| **Service URL**             | Where users reach the service                                                                                       | HTTPS, maximum 512 characters, must work                                                                                                         | `https://service.example.nl/permit`                                    |
| **Information page URL**    | Optional page with more detail                                                                                      | Maximum 512 characters                                                                                                                           | `https://service.example.nl/over`                                          |
| **Privacy policy URL**      | Your privacy statement                                                                                              | Maximum 512 characters. Required when you request attributes.                                                                                    | `https://service.example.nl/privacy`                                       |
| **Public**                  | Whether the service is listed as publicly available                                                                 | "Yes" requires a public web page                                                                                                                 | Yes                                                                        |
| **Public domain**           | Whether your organization is an administrative body under Article 1:1 of the General Administrative Law Act (Awb) | Required for European login                                                                                                                      | Yes                                                                        |
| **Intermediation**          | Whether another organization may offer your service as an intermediary                                              | Default: no. If yes, list the intermediaries' OINs.                                                                                              | No                                                                         |
| **Other brokers**           | Other brokers that also serve this service                                                                          | Simptel is the main broker for the entry                                                                                                         | None                                                                       |
| **Portal**                  | Whether this is a portal for your other services                                                                    | Can't be changed later                                                                                                                           | No                                                                         |
| **Encryption certificate**  | The SHA-256 fingerprint of your accepted encryption certificate                                                     | Must already be accepted by us                                                                                                                   | Fingerprint                                                                |
| **Environment**             | Pre-production first, production later                                                                              | One ticket per environment                                                                                                                       | Pre-production                                                             |

{% hint style="danger" %}
**Everything in the service catalog is public.** Never use placeholder addresses, example domains, internal server names, internal project names or internal reference numbers in any field. We reject requests that contain them.
{% endhint %}

## Publish your first service

1. **Choose the level of assurance and who may be represented**, based on your risk analysis.
2. **Write the name and description** for the person who decides whether to give a colleague an authorization. Keep within the limits and include the Dutch text.
3. **Prepare your real web addresses.** Publish the service page and privacy statement, or reserve their final addresses. Every address must use HTTPS, work, and belong to you.
4. **Open a ticket for pre-production** with all the information above.
5. **Answer our questions.** We check your details and create the entry. You receive _accepted_, or a list of things to correct.
6. **Store your identifiers.** We send you the ServiceID, the ServiceUUIDs and the index that your application must use. See <a href="../implementation/connect-your-own-saml-application.md" target="_blank">Connect your application</a>.
7. **Check the entry in the test network catalog** (see [Check that your service is published](publish-and-manage-services.md#check-that-your-service-is-published)).
8. **Test the login in pre-production.** A catalog entry alone doesn't prove that login works.
9. **Request production** in a new ticket and confirm that your details are final. We publish after your onboarding is _approved for production_.
10. **Check the production entry** and confirm in your ticket.

## Add, change or remove services

When you have more than one service, send all changes together in **one ticket** with one row per service. We assess each row separately, so a problem in one row doesn't hold up the others.

### Types of change

| Type        | What it means                                                                                                                | ServiceUUID           | Effect on users' authorizations                                                         |
| ----------- | ---------------------------------------------------------------------------------------------------------------------------- | --------------------- | --------------------------------------------------------------------------------------- |
| **Add**     | A new service next to your existing ones                                                                                     | New                   | None on your other services                                                             |
| **Change**  | Edit a detail that doesn't change what the service is, such as a URL, a corrected description or an extra optional attribute | Stays the same        | None                                                                                    |
| **Replace** | A new service takes over from an old one. Always needed for a new level of assurance or portal setting.                      | New                   | **Authorizations for the old service don't carry over.** Users need new authorizations. |
| **Suspend** | Logins for the service are refused for a while                                                                               | Stays the same        | Kept, but can't be used while suspended                                                 |
| **Delete**  | The service is removed from the catalog                                                                                      | Retired, never reused | Can no longer be used                                                                   |

If a change turns out to alter what the service is, we treat it as a Replace and tell you.

### What to include in your ticket

Fill in every column for every row. Write _unchanged_ or _not applicable_ instead of leaving a cell empty.

| Column                                                | Example                                           |
| ----------------------------------------------------- | ------------------------------------------------- |
| Row number                                            | 2                                                 |
| Type of change                                        | Replace                                           |
| ServiceID (empty for Add)                             | `urn:etoegang:DV:00000001123456789000:services:2` |
| ServiceID being replaced (Replace only)               | `…:services:2`                                    |
| Service name and description                          | See the table above                               |
| Level of assurance                                    | EH3                                               |
| Who may be represented, and any branch restriction    | Chamber of Commerce number                                        |
| Requested attributes                                  | None                                              |
| Web addresses                                         | `https://service.example.nl/permit`           |
| Public                                                | Yes                                               |
| Index your application will use for this service      | 2                                                 |
| Wanted production date                                | March 15, 2027                                    |
| End date of the old service (Replace and Delete only) | June 30, 2027                                     |

### Steps

1. **List all your services** and choose a type of change for each one. A new level of assurance or portal setting is always a Replace.
2. **Plan the impact on users.** For every Replace and Delete, decide how long the old and new services run side by side, and how you inform users.
3. **Prepare your application.** Give each service its own index. See <a href="../implementation/connect-your-own-saml-application.md" target="_blank">Connect your application</a>.
4. **Open one ticket** with the full table.
5. **We review each row** and reply per row: accepted, a question, or rejected with a reason.
6. **We set up the accepted rows in pre-production** and confirm which rows are included and which are held back.
7. **Test every service in pre-production.** At a minimum, check that each service's index leads to its own ServiceID, that the level of assurance is enforced, that attributes arrive as expected, and that your unchanged services still work.
8. **Approve production per row** in your ticket. You can approve some rows and hold others.
9. **We publish the approved rows to production** and confirm the publication time per row.
10. **Check the network catalog,** then switch your application to the new indexes and inform your users.
11. **Close a Replace:** on the agreed end date, we delete the old service after your written confirmation.

{% hint style="warning" %}
**Replacing a service:** keep the old and new services available side by side until your users have new authorizations. Only then ask us to delete the old service.
{% endhint %}

### Undoing a change

| Type    | How to undo it                                                                                                           |
| ------- | ------------------------------------------------------------------------------------------------------------------------ |
| Add     | Ask us to delete the new service                                                                                         |
| Change  | Ask us to change it back, and give the previous values                                                                   |
| Replace | Before the old service is deleted: keep using the old service and delete the new one. After deletion, you can't undo it. |
| Suspend | Ask us to resume it. We check that the reason for the suspension has been resolved.                                      |
| Delete  | You can't undo it. A service that is added again gets a new ServiceUUID and needs new authorizations.                    |

Every reversal is a new catalog change and goes through the same publication stages.

To remove a single service while you remain a customer, use Delete. To end your agreement, see <a href="../support/offboard-as-a-service-provider.md" target="_blank">Offboard as a service provider</a>.

## Check that your service is published

Your service passes through these stages:

| Stage                 | What has happened                                     | What works                                            |
| --------------------- | ----------------------------------------------------- | ----------------------------------------------------- |
| Received              | Your ticket is complete                               | Nothing yet                                           |
| Set up                | Your entry exists in the European Identity Hub for that environment | Nothing in the network yet                            |
| Published             | We have added it to our signed catalog file           | Waiting for Logius                                    |
| Collected             | Logius has merged it into the network catalog         | Visible in the network catalog                        |
| Active in the network | All participants have loaded the new catalog          | Authorizations can be registered and users can log in |

See <a href="../../#how-changes-reach-the-eherkenning-network" target="_blank">How changes reach the eHerkenning network</a> for the time limits.

To check your entry:

1. Open the network catalog:
   * Production: `https://aggregator.etoegang.nl/1.13/servicecatalog.xml`
   * Test network: `https://aggregator.etoegang.nl/test/1.13/servicecatalog.xml`
2. Search the file for your OIN or your ServiceUUID.
3. Check that the name, level of assurance, web addresses and broker are exactly as you approved them.

You can also do this from the command line, for example:

```bash
curl -fsS -o servicecatalog.xml https://aggregator.etoegang.nl/1.13/servicecatalog.xml
grep -c "00000001123456789000" servicecatalog.xml
```

A result greater than 0 means your OIN appears in the file. Wait 2 hours after your entry appears before you tell users that they can register authorizations.

{% hint style="info" %}
If Logius rejects our catalog file, none of our changes are processed until a corrected file is published. We tell you if this delays your entry.
{% endhint %}

## Common reasons for rejection

* Placeholder or internal values in any field.
* _Public_ is set to yes, but there is no public web page.
* The description can't be used to decide on an authorization.
* The level of assurance or who may be represented doesn't match the description.
* Attributes are requested without a privacy policy URL or a purpose statement.
* Intermediation is requested without the required consent.
* The service requests the citizen service number (BSN). This is currently not supported.
* A text is too long, or the Dutch text is missing.
* The certificate is a signing certificate, has expired, or isn't a PKIoverheid certificate.

If another participant reports an error in your published entry, we contact you and the correction starts again from the ticket step.

## Urgent withdrawal

If an entry must be withdrawn urgently, for example because a wrong address misleads users, mark your ticket _urgent withdrawal_ and use the urgent contact route. A withdrawal still goes through the normal publication stages. Authorizations for a withdrawn service don't carry over to a new one.

## Records to keep

Keep your risk analysis for the level of assurance, your tickets, the approved details, and a dated copy of your entry from the network catalog.

## Next steps

* [Request additional attributes](request-additional-attributes.md)
* [Test your connection and go live](../implementation/test-and-go-live.md)
