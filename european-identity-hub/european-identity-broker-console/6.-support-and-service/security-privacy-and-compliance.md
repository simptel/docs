---
description: >-
  This page explains how we protect the eID Hub, which data we process, and
  how we are supervised.
---

# Security, privacy and compliance

{% hint style="info" %}
**Who is this for?** Your security officer, your privacy officer (_FG_) and your procurement team.
{% endhint %}

## Who we are

**Simptel Services B.V.** (Chamber of Commerce 91391199, OIN 00000003913911990000) is the broker (_herkenningsmakelaar_) in the Electronic Access Services Trust Framework (eTD). Simptel Services B.V. is part of Simptel and its subsidiaries.

## Supervision

* **Logius** manages the trust framework and the network on behalf of the Ministry of the Interior and Kingdom Relations.
* The **Dutch Authority for Digital Infrastructure** (_Rijksinspectie Digitale Infrastructuur_, RDI) supervises the participants, including us.
* The trust framework requires us to report to the supervisor when we have reason to believe that a service provider no longer meets its obligations.

## Certification and testing

* Simptel and its subsidiaries hold an **ISO/IEC 27001:2022** certificate for their information security management system, issued by an accredited certification body.
* An independent specialist tests our broker at least **once a year**, and directly after every new interface release of the trust framework. Findings rated High are solved under a corrective action plan that we share with the supervisor.

## How we protect the service

| Measure | What it means for you |
| --- | --- |
| **Signed and encrypted messages** | Messages between you, us and the other participants are signed with PKIoverheid certificates and sent over mutual TLS, following the NCSC guidelines for TLS. |
| **Keys in a hardware security module** | Our private keys are kept in a cloud HSM and can't be exported. |
| **Separate environments** | Pre-production and production use separate systems, keys and certificates. |
| **Controlled changes** | Every change to the eID Hub is reviewed, tested in pre-production and approved before it goes live. |
| **Monitoring and threat information** | We monitor the service day and night and use the advisories of the Dutch National Cyber Security Centre (NCSC). |
| **Hosting in the European Union** | The eID Hub runs in data centers in the European Union. |

## Which data we process

As a broker, we pass login messages between your service and the other participants. We don't store the personal data that authentication services and authorization registers hold about users.

| Data | Why | How long |
| --- | --- | --- |
| Your organization and service details | To publish your services and run your connection | For the duration of the agreement, and after that as long as the trust framework requires |
| Login messages and logs | To route logins, solve problems, and answer questions about past logins as the trust framework requires | For the retention period set by the trust framework and the law |
| Attributes about users | Passed on to you **encrypted for your service**, exactly as received. We can't read them. | Not stored by us |

We process personal data on your behalf under a **data processing agreement**. The sub-processors that we use are listed on our legal pages.

## Requests for archived data

The trust framework allows you, users, investigative authorities and the supervisor to request archived login data in specific cases, for example when a user appeals against a decision that was based on a login. Send such a request through the support portal. We check the identity, authority and legal basis of every requester before we share anything.

## Your own responsibilities

Security is a shared responsibility. You keep your own private keys safe, check the signature and audience of every login result, and use the login result only for the service it was issued for. See [Your obligations as a service provider](../1.-getting-started/your-obligations-as-a-service-provider.md).

## Related

* [Get support and report incidents](get-support-and-report-incidents.md)
* [Service levels](service-levels.md)
