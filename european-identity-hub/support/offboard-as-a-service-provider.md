# Offboard as a service provider

This guide explains how to end your use of Simptel as your eHerkenning broker in a controlled way. You can stop your services, or move them to another broker so that users can keep logging in. It also explains what happens if your service is suspended, or if Simptel leaves the trust framework.

{% hint style="info" %}
**Who is this for?** The person who signs for your organization, the contract owner, your technical administrator, your communication lead and your privacy officer.
{% endhint %}

{% hint style="info" %}
**Removing just one service?** You don't need to offboard. Ask us to delete that service. See [Publish and manage your services](../configure/publish-and-manage-services.md#add-change-or-remove-services).
{% endhint %}

The notice period, deadlines and retention periods that apply to you are set out in **your signed agreement**. Where this guide and your agreement differ, your agreement applies.

## Leaving as a customer

### Before you begin

* **Who may give notice:** only someone who may legally bind your organization, such as a statutory director or someone with a written power of attorney. We check this in the same way as during onboarding. A request from a technical contact alone is not accepted.
* **Know your contract terms:** check the initial term and notice period in your agreement.
* **Moving to another broker?** Make sure you have an agreement, or a planned signing date, with your new broker. We don't choose another broker for you.

### Decide per service: stop or move

| Option                     | What it means for your users                                                                                       |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| **Move to another broker** | Your services keep their ServiceUUID. Users' existing authorizations keep working, so they don't need new ones.    |
| **Stop**                   | Users can no longer log in to the service with eHerkenning, and their authorizations for it can no longer be used. |

Authorizations are registered at the authorization registers, not with us. We can't move or keep them for you.

### What you need to provide

| Information                   | Rules                                                                                    | Example                              |
| ----------------------------- | ---------------------------------------------------------------------------------------- | ------------------------------------ |
| **Organization and OIN**      | As registered during onboarding                                                          | Example B.V., `00000001123456789000` |
| **Signatory**                 | Name and role of the person who signs the notice                                         | Statutory director                   |
| **Stop or move**              | Per service                                                                              | Move                                 |
| **List of services**          | Every ServiceID and ServiceUUID, per environment                                         | `…:services:1`, `…:services:2`       |
| **New broker** (moving only)  | Name and OIN of your new broker                                                          | Example Broker B.V.                  |
| **Switch or stop moment**     | Date and time, after the end of your notice period and outside your busy hours           | June 30, 2027, 20:00                 |
| **End date of the agreement** | In line with your notice period                                                          | June 30, 2027                        |
| **Communication plan**        | How and when you inform users, for every service that stops                              | Attached                             |
| **Legal holds**               | Whether any dispute or investigation requires data to be kept. If yes, a contact person. | No                                   |
| **Configuration export**      | Whether you want an export of your configuration                                         | Yes                                  |

### How to give notice

Do both:

1. Send a **signed written notice** to the contract contact named in your agreement.
2. Open a ticket in the support portal with the subject _Offboarding: \<organization>_ for the practical work.

{% hint style="warning" %}
A ticket alone is not a notice of termination. Your notice period only starts when we receive the signed notice.
{% endhint %}

### Steps

1. **List your services** and choose stop or move for each one. Check that every ServiceID under your OIN in the network catalog (`https://aggregator.etoegang.nl/1.13/servicecatalog.xml`) is on your list.
2. **Plan the impact on users.** Decide how and when you inform users and authorization holders about services that stop.
3. **Send the signed notice and open the ticket.**
4. **We confirm** receipt, check the signatory, confirm the end date under your agreement, and compare your list of services with our records.
5. **We agree an offboarding plan with you:** per service, whether it moves or stops, the dates, the contacts, any overlap period, and who informs whom.
6. **Inform your users** as agreed in the plan. Tell them the date, what changes when they log in, and whether their authorizations stay valid.
7. **Moving only: connect and test at your new broker.** During the overlap, your new broker is listed as an additional broker for your services. At the agreed moment, your new broker takes over as the main broker, with the same ServiceUUIDs. Make sure a test login through your new broker works **before** the switch.
8. **We remove or hand over your service entries** at the agreed moment and publish the change. From then on, we refuse login requests for those services.
9. **Check the result in the network.** After the publication stages, your ServiceIDs should no longer appear under Simptel (stop), or should appear under your new broker (move). See <a href="../../#how-changes-reach-the-eherkenning-network" target="_blank">How changes reach the network</a>.
10. **Remove Simptel from your systems:** our broker metadata, our addresses, our certificates and any allow-list entries. If you are moving, replace them with those of your new broker.
11. **Decide what to do with your certificates.** They belong to you. Outside TF Platform, we never held your private keys.
    * If you use TF Platform: your key pairs are stored in your TF Platform tenant. If you generated the key pair in TF Platform, the private key can't be exported, so order a new certificate for your new broker. Remove your key pairs from the tenant, or delete the tenant, when you no longer need them.
    * If you keep using the same certificate with your new broker: keep it, and **don't** revoke it.
    * If you stop using it: ask your certificate provider to revoke it, and destroy the private key according to your own policy.
12. **We close everything down on the end date.** You don't need to do anything in the Service Provider Console. We remove your organization from the Service Provider Console, switch off your pre-production and production connections, remove your metadata and certificates from our active configuration, and close any accounts and test access of your staff.
13. **We send you** the configuration export (if requested), a final report, and written confirmation that your agreement has ended.
14. **We complete the closure checklist together** and close the ticket.

### Closure checklist

You and we both confirm each line in writing. Anything that can't be confirmed stays open, with a person responsible and a date.

| # | Nothing remains of                                           | Checked by                             |
| - | ------------------------------------------------------------ | -------------------------------------- |
| 1 | Your service entries under Simptel in the production catalog | You and Simptel                        |
| 2 | Your service entries in the test network catalog             | Simptel, you confirm                   |
| 3 | Your organization in the Service Provider Console            | Simptel                                |
| 4 | Your metadata and certificates in our active configuration   | Simptel                                |
| 5 | Our metadata, addresses and certificates in your application | You                                    |
| 6 | Accounts and test access of your staff                       | Simptel, you confirm the list of names |
| 7 | Your staff in our notification lists                         | Simptel                                |
| 8 | Open tickets, incidents or change requests                   | Simptel                                |
| 9 | Invoices after the end date                                  | You and Simptel                        |

### What we keep and what we delete

| Data                                                                          | After the end date                                                                                                                                       |
| ----------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Your onboarding and evidence file (agreement, self-declaration, test results) | **Kept**, because the trust framework requires us to be able to show it to the supervisor                                                                |
| Records of logins and signed messages                                         | **Kept** for the retention period that applies under the trust framework and your agreement. You can still request archived evidence during this period. |
| Your configuration and service details                                        | Removed from our active configuration. You receive the export if you asked for it.                                                                       |
| Contact details of your staff                                                 | Deleted when no longer needed, except where they are part of the evidence file                                                                           |
| Data under a legal hold                                                       | Kept unchanged until the hold ends                                                                                                                       |

You can ask for written confirmation of deletion per type of data.

### If something goes wrong

| Situation                                        | What happens                                                                  | What you do                                                                              |
| ------------------------------------------------ | ----------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| The notice is not signed by an authorized person | Not accepted. The notice period doesn't start.                                | Send it again with the right signatory or a power of attorney                            |
| Your new broker isn't ready at the switch moment | The switch is postponed. Your services stay with us while the agreement runs. | Agree a new moment before the end date. Ask in writing for an extension if needed.       |
| Logins fail after the switch                     | We and your new broker compare the published entries                          | Report it to both brokers. Moving back to us is only possible while your agreement runs. |
| Logius rejects a catalog file                    | No change takes effect until a corrected file is published                    | Wait for our confirmation before you change your application                             |
| You want to withdraw your notice                 | Only possible with our written agreement                                      | Send a signed withdrawal before the stop moment                                          |

After the end date, returning means a new onboarding. See <a href="../get-started/onboard-as-a-service-provider.md" target="_blank">Onboard as a service provider</a>.

## If we suspend your service

A suspension is temporary. It is not a termination, but it can lead to one.

| Who decides          | Reason                                                                                             |
| -------------------- | -------------------------------------------------------------------------------------------------- |
| Simptel              | Your systems or connection don't meet the security requirements. We give you the reasons.          |
| Simptel              | There is an acute danger to the safe operation of the network. We consult the supervisor.          |
| The supervisor (RDI) | The supervisor decides on enforcement. We must then suspend or end our service to you immediately. |
| Simptel              | Any other reason set out in your signed agreement                                                  |

**What you notice:** login requests for the suspended service are refused. Your catalog entries and your users' authorizations are not deleted.

**What you receive:** a written notice with the scope of and reasons for the suspension. Where possible we send it in advance, otherwise immediately afterwards.

**What you do:**

1. Tell your users that login is unavailable and offer an alternative channel.
2. Reply in the ticket named in the notice with your contact person for the case.
3. Resolve the cause and send us evidence.
4. Ask us to resume. We check that the cause has been resolved and that you still meet the onboarding conditions. After a decision by the supervisor, we can only resume with the supervisor's consent.

If the cause can't be resolved, or the supervisor decides so, the suspension becomes a termination, and steps 8 to 14 above apply.

## If Simptel leaves the trust framework

If Simptel stops being a broker in the trust framework, your agreement ends automatically, as set out in the terms of use. Our exit plan then applies, in one of two ways:

* **Transfer to a successor.** Another admitted broker takes over the service. We tell you which broker, what changes for you, and what you need to do.
* **Stop without a successor.** You choose a new broker yourself. We give you **at least 60 calendar days** notice before the final service date, together with your configuration and migration information.

In both cases we:

* inform you in writing as soon as the decision is made
* give you as much time as possible to move to another broker
* cooperate so that your services can continue

What you do:

1. Read the registered letter with the end date and your options.
2. Choose a new broker yourself. We can't choose one for you or guarantee that a broker will accept you.
3. Follow steps 5 to 14 above, as a move. Keeping the same ServiceUUIDs keeps your users' authorizations valid.
4. You receive your configuration and migration information, and a final confirmation.

## Records to keep

Keep your signed notice, the offboarding plan, your user communication, your test result at the new broker, the export, the final report, the written confirmation and the signed closure checklist.

## Next steps

* [Get support and report incidents](get-support-and-report-incidents.md)
