---
description: >-
  This page explains how we protect the European Identity Hub, which data we process, and
  how we are supervised.
---

# Security, privacy and compliance

{% hint style="info" %}
**Who is this for?** Your security officer, your privacy officer (_FG_) and your procurement team.
{% endhint %}

## Who we are

**Simptel Services B.V.** (Chamber of Commerce 91391199, OIN 00000003913911990000) is the broker in the [Electronic Access Services Trust Framework (eTD)](https://afsprakenstelsel.etoegang.nl/). Simptel Services B.V. is part of Simptel and its subsidiaries.

## Supervision

* **Logius** manages the trust framework and the network on behalf of the Ministry of the Interior and Kingdom Relations.
* The **Dutch Authority for Digital Infrastructure** (RDI) supervises the participants, including us.
* The trust framework requires us to report to the supervisor when we have reason to believe that a service provider no longer meets its obligations.

## Certification and testing

* Simptel and its subsidiaries hold an **ISO/IEC 27001:2022** certificate for their information security management system, issued by an accredited certification body.
* An independent specialist tests our broker at least **once a year**, and directly after every new interface release of the trust framework. Findings rated High are solved under a corrective action plan that we share with the supervisor.


Want to test the security of your own integration? Contact us first. See [Penetration testing your integration](penetration-testing-your-integration.md).
## Due diligence on Simptel

For your own due diligence on Simptel as a supplier, start at our **trust center**: [trust.simptel.com](https://trust.simptel.com). It shows our certifications, security policies and compliance documents, and lets you request access to documents that are shared under a non-disclosure agreement. If you have questions that the trust center doesn't answer, ask them in a ticket at **eid-support@simptel.com**.

## Support for your audit

As a service provider, you may need to show your auditor that your eHerkenning login meets the requirements of the trust framework, for example in a third-party memorandum (TPM). We support you and your auditor with this. Start with the documents in our [trust center](https://trust.simptel.com), and request what you need beyond that:

* We provide information about our part of the login chain: our certification, our penetration testing, how we protect the service and how we process data.
* We answer questions from your auditor about the broker and your configuration with us.
* We provide evidence about your own connection, such as your published services, your registered certificates and the test results of your go-live.

Request audit support through a ticket at **eid-support@simptel.com**. Mention the audit, the period it covers, the deadline and the questions of your auditor. Some documents are confidential and are shared only under a non-disclosure agreement.

## How we protect the service

| Measure | What it means for you |
| --- | --- |
| **Signed and encrypted messages** | Messages between you, us and the other participants are signed with PKIoverheid certificates and sent over mutual TLS, following the NCSC guidelines for TLS. |
| **Keys in a hardware security module** | Our private keys are kept in a cloud HSM and can't be exported. |
| **Separate environments** | Pre-production and production use separate systems, keys and certificates. |
| **Controlled changes** | Every change to the European Identity Hub is reviewed, tested in pre-production and approved before it goes live. |
| **Monitoring and threat information** | We monitor the service day and night and use the advisories of the Dutch National Cyber Security Centre (NCSC). |
| **Hosting in the European Union** | The European Identity Hub runs in data centers in the European Union. |

## Which data we process

As a broker, we pass login messages between your service and the other participants. We don't store the personal data that authentication services and authorization registers hold about users.

| Data | Why | How long |
| --- | --- | --- |
| Your organization and service details | To publish your services and run your connection | For the duration of the agreement, and after that 7 years, as the trust framework requires |
| Login messages and logs | To route logins, solve problems, and answer questions about past logins as the trust framework requires | 7 years, as the trust framework requires. After that, they are destroyed. |
| Attributes about users | Passed on to you **encrypted for your service**, exactly as received. We can't read them. | Not stored by us |

We process personal data on your behalf under a **data processing agreement**. The sub-processors that we use are listed on our legal pages.

## Requests for archived data

The trust framework allows you, users, investigative authorities and the supervisor to request archived login data in specific cases, for example when a user appeals against a decision that was based on a login. Send such a request through the support portal. We check the identity, authority and legal basis of every requester before we share anything.

## Your own responsibilities

Security is a shared responsibility. You keep your own private keys safe, check the signature and audience of every login result, and use the login result only for the service it was issued for. See [Your obligations as a service provider](../get-started/your-obligations-as-a-service-provider.md).

## Related

* [Get support and report incidents](get-support-and-report-incidents.md)
* [Service levels](service-levels.md)
