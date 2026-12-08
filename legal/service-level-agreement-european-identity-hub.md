# Service Level Agreement: European Identity Hub

This document was last updated on December 9, 2026.

> At Simptel, transparency and trust are the foundation of our business. This page provides access to the statements, terms, policies, and conditions that govern and protect both you and Simptel when using our platforms and services.
>
> For reference, earlier versions are archived on GitHub. The most recent version published here or at https://docs.simptel.com/legal shall always prevail and apply.
>
> By accessing or using Simptel's services, you acknowledge and agree that these terms and policies form a binding agreement between you and Simptel, governed by and construed in accordance with Dutch law.

This Service Level Agreement ("European Identity Hub SLA") applies to the **European Identity Hub** of **Simptel Services B.V.**, Stadhuisplein 10, 5611 EM Eindhoven, Netherlands, Chamber of Commerce 91391199, VAT NL865640774B01 (the **Supplier**). It forms part of the Agreement together with the [Service-Specific Terms](service-specific-terms.md) and the general [Terms and Conditions](terms-and-conditions.md), and replaces the general [Service Level Agreement](service-level-agreement.md) for the European Identity Hub. The service levels are at least those of the Electronic Access Services Trust Framework (eTD), in its most recent version as published at [afsprakenstelsel.etoegang.nl](https://afsprakenstelsel.etoegang.nl/). Where a signed contract with the Customer sets different service levels, the signed contract prevails.

---

## 1. Definitions

* **Production**: the live environment of the European Identity Hub, connected to the production network of the Trust Framework.
* **Pre-production**: the test environment of the European Identity Hub, connected to the test network of the Trust Framework.
* **Working Day**: Monday to Friday, excluding Dutch national holidays.
* **Working Hours**: 09:00 to 17:00 Europe/Amsterdam time on a Working Day.
* **Maintenance Windows**: Monday to Saturday from 00:00 to 06:00, and from Saturday 20:00 to Sunday 06:00, Europe/Amsterdam time, as set by the Trust Framework.
* **Incident**: an event outside normal operation that may affect the quality, availability, integrity or confidentiality of the European Identity Hub, expected to last less than four hours and involving only the Supplier.
* **Calamity**: an event that is expected to last longer than four hours, involves at least two participants of the Trust Framework, causes direct and serious hindrance, affects confidentiality or integrity, or is a notifiable personal data breach.
* **Crisis**: an event that is expected to last longer than 48 hours, involves several participants, has a major effect on confidence in the Trust Framework, has political implications, or arises from a fundamental legal or technical vulnerability.
* **Availability Page**: the public status page of the Supplier at [simptel.statuspage.io](https://simptel.statuspage.io).
* **Agreements and Procedures File**: the document with the operational arrangements, contacts and the 24/7 emergency route agreed between the Supplier and the Customer.

Other terms have the meaning given in the Service-Specific Terms.

---

## 2. Service Levels in Production

| Measure | Service level |
| --- | --- |
| Availability | At least **99.5% per calendar month**, 24 hours a day, 7 days a week, outside the Maintenance Windows |
| Response time | At least **95%** of messages answered within **2 seconds**, and at least **99%** within **5 seconds** |
| Capacity | At least **100 concurrent messages** while meeting the response times |

Pre-production has no availability commitment. The Supplier keeps Pre-production available in the test network as required by the Trust Framework and answers bug reports in the test network within one (1) Working Day.

---

## 3. Measurement

1. The Supplier measures availability and response times continuously with external monitoring, per calendar month.
2. Availability is calculated as:

```
(total minutes in the month - excluded minutes - downtime minutes)
÷ (total minutes in the month - excluded minutes) × 100%
```

3. Excluded from the calculation are:
   * planned maintenance within the Maintenance Windows, announced as set out in section 7;
   * unavailability caused by other participants of the Trust Framework, such as authentication services, authorization registers or the eIDAS connection, or by the network services of the Scheme Operator;
   * unavailability caused by the Customer, its applications, its configuration or its certificates;
   * force majeure as defined in the Service-Specific Terms;
   * planned login methods or features that the Supplier has marked as planned, beta or early access.
4. On request, the Supplier reports the availability and response times of the previous month to the Customer.

---

## 4. Support

| Channel | Use | Hours |
| --- | --- | --- |
| Support portal: **eid-support@simptel.com** | Questions, change requests and disruptions | Working Hours |
| 24/7 emergency route in the Agreements and Procedures File | Calamities, crises and security incidents | 24 hours a day, 7 days a week |
| Availability Page | Current status, planned maintenance and disruptions | Always |

1. Only authorized contacts of the Customer may contact support. The Customer's users contact the Customer.
2. Support does not include custom development or debugging of the Customer's own code. Developers of the Customer can join the developer program of the Supplier.
3. The Customer never sends private keys, passphrases or copies of identity documents.

---

## 5. Response and Resolution Times

| Activity | Time |
| --- | --- |
| Acknowledgement of a support request, with a ticket number | Within **4 Working Hours** |
| Answer to or solution of a support request | Within **5 Working Days** |
| Resolution target for an Incident | Within **4 hours** |
| Publication of a complete service catalog change | Within **2 Working Days** after the information is complete |
| Loading of a published catalog change by all participants | Within **2 hours** after publication, by the network |
| Implementation of a new attribute catalog of the Trust Framework | Within **24 hours** in Pre-production, and within **24 hours** of publication in Production |
| Answer to a bug report in the test network | Within **1 Working Day** |
| Offboarding plan after a notice of termination | Within **5 Working Days** |

---

## 6. Incidents, Calamities and Crises

1. The Supplier classifies every event as an Incident, Calamity or Crisis, reports it to the Scheme Operator as required by the Trust Framework, and informs the affected Customers.
2. During a Calamity or Crisis, the Supplier keeps a contact person available 24 hours a day, 7 days a week through the emergency route in the Agreements and Procedures File.
3. For every period of unavailability, the Availability Page shows the type of situation, an explanation, the start date and time, the expected duration, where to get help and the end date and time. An entry stays visible for at least **24 hours** after the service is restored.
4. If a personal data breach at the Supplier affects the Customer's data, the Supplier informs the Customer **without undue delay**, as set out in the [Data Processing Addendum](data-processing-addendum-dpa/README.md).
5. After a Calamity or Crisis, the Supplier holds a post-incident review.

---

## 7. Maintenance and Announcements

1. Planned maintenance takes place within the Maintenance Windows and is announced at least **two weeks in advance** on the Availability Page and by email to the Customer.
2. Emergency maintenance is announced at least **24 hours in advance**, or as soon as reasonably possible when an immediate risk to the service requires it.
3. A change of the Supplier's signing or encryption certificates is announced at least **two weeks in advance**, with new broker metadata. The Customer loads the new metadata before the announced date.
4. A new interface version of the Trust Framework is announced with a migration plan. The previous interface version stays supported for as long as the Trust Framework requires for migration.

---

## 8. Changes and Go-live

1. Every change is set up and tested in Pre-production before it is made in Production.
2. The Supplier makes a change in Production only after the Customer's written approval, and for a first go-live only after a passed dry run.
3. The Supplier supports the Customer during the activation window and checks the first production logins with the Customer.

---

## 9. Security and Resilience

1. The Supplier maintains an ISO/IEC 27001:2022 certified information security management system and holds a SOC 2 Type II report. Certifications and compliance documents are available in the trust center at [trust.simptel.com](https://trust.simptel.com).
2. An independent party tests the European Identity Hub at least once a year and after every new interface release of the Trust Framework. Findings rated High are resolved under a corrective action plan that is shared with the Supervisor.
3. The Supplier maintains a continuity plan, which it tests every year, and an exit plan, which it exercises at least every two years.

---

## 10. Service Credits

Service credits apply only where they are agreed in a signed contract with the Customer.

---

## 11. Updates

The Supplier may update this European Identity Hub SLA, for example after a new version of the Trust Framework. The service levels never fall below those of the Trust Framework. The latest version is always available at [docs.simptel.com/legal](https://docs.simptel.com/legal/).
