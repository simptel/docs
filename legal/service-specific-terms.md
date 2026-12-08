# Service-Specific Terms

This document was last updated on December 9, 2026.

> At Simptel, transparency and trust are the foundation of our business. This page provides access to the statements, terms, policies, and conditions that govern and protect both you and Simptel when using our platforms and services.
>
> For reference, earlier versions are archived on GitHub. The most recent version published here or at https://docs.simptel.com/legal shall always prevail and apply.
>
> By accessing or using Simptel's services, you acknowledge and agree that these terms and policies form a binding agreement between you and Simptel, governed by and construed in accordance with Dutch law.

These Service-Specific Terms form an extension to the general [Terms and Conditions](terms-and-conditions.md) of **Simptel Services B.V.**, Stadhuisplein 10, 5611 EM Eindhoven, Netherlands, Chamber of Commerce 91391199, VAT NL865640774B01 (the **Supplier**).

These Service-Specific Terms apply exclusively to the **European Identity Hub**. In the event of conflict, these Service-Specific Terms prevail only with respect to their subject matter. All other provisions of the general Terms and Conditions remain unchanged and fully applicable.

---

## 1. Definitions

* **European Identity Hub**: the software-as-a-service solution of the Supplier through which the Supplier, as broker in the Trust Framework, connects the online services of the Customer to eHerkenning and to European login under the eIDAS Regulation, including the Service Provider Console.
* **Service Provider Console**: the web application in which the Customer views its organization, verification status, services, clients, certificates and login statistics, and submits requests to the Supplier.
* **Trust Framework**: the Electronic Access Services Trust Framework (eTD) that governs eHerkenning, including its Operational Handbook, service levels, communication rules and templates, in its most recent version as published at [afsprakenstelsel.etoegang.nl](https://afsprakenstelsel.etoegang.nl/).
* **Broker**: the role in the Trust Framework that connects service providers to the admitted authentication services and authorization registers of the network.
* **Service Provider**: the Customer in its role as service provider in the Trust Framework, whose online services are made available to users through the European Identity Hub.
* **Scheme Operator**: Logius, which manages the Trust Framework and the network on behalf of the Ministry of the Interior and Kingdom Relations.
* **Supervisor**: the Dutch Authority for Digital Infrastructure (RDI), which supervises the participants of the Trust Framework.
* **Pre-production**: the test environment of the European Identity Hub, connected to the test network of the Trust Framework.
* **Production**: the live environment of the European Identity Hub, connected to the production network of the Trust Framework.
* **Self-Declaration**: the service provider self-declaration on the most recent template of the Trust Framework, signed by an authorized representative of the Customer.
* **European Identity Hub SLA**: the [Service Level Agreement for the European Identity Hub](service-level-agreement-european-identity-hub.md).

All other definitions are governed by the general Terms and Conditions.

---

## 2. Scope and Role

1. The Supplier is admitted to the Trust Framework as broker and performs this role through the European Identity Hub.
2. The European Identity Hub currently offers eHerkenning and European login (eIDAS 1.0). The supported interface versions and login methods, including planned login methods, are listed in the documentation at [docs.simptel.com](https://docs.simptel.com/european-identity-hub/reference/supported-specifications-and-login-methods). A login method or interface version that is listed as planned is not part of the service until the Supplier announces its availability.
3. Services that require the citizen service number (BSN) are not part of the service until the Supplier announces their availability.

---

## 3. Applicable Framework

1. The Trust Framework applies to the European Identity Hub and to the Customer in its role as Service Provider. Where the Trust Framework sets a stricter requirement than these Service-Specific Terms, the Trust Framework prevails.
2. The terms of use for service providers of the Trust Framework form part of the Agreement.
3. The Customer is responsible for checking the most recent version of the Trust Framework.

---

## 4. Order of Precedence

In the event of inconsistency between contractual documents, the following order applies:

1. Agreement or Order Form
2. These Service-Specific Terms
3. The European Identity Hub SLA
4. The general [Terms and Conditions](terms-and-conditions.md)

---

## 5. Onboarding, Verification and Commencement

1. Access to the European Identity Hub commences on the date specified in the Agreement.
2. Before any configuration is made, the Supplier verifies the Customer: the identity of the persons who apply and sign, through an eHerkenning login on behalf of the Customer; the Customer's organization against the OIN register, the Trade Register of the Chamber of Commerce and, where possible, other public registers; the authority of the signatory; the Customer's PKIoverheid certificates; the Self-Declaration; and the signed agreement set.
3. The Supplier repeats the verification every year and after a change to the Customer's name, legal form, OIN, Chamber of Commerce number, signatory or certificate holder. The Customer provides a new Self-Declaration every year when requested.
4. The Customer's users sign in to the Service Provider Console only through the Customer's own OpenID Connect provider, which the Supplier configures for Pre-production and Production. The Customer manages who has access in its own provider.

---

## 6. Pre-production, Go-live and Changes

1. Every connection and every change, including a new service, attribute or certificate, is set up and tested in Pre-production before it is made in Production. There are no exceptions for small or urgent changes.
2. Before the first go-live, the Customer runs a dry run of the go-live in Pre-production with the Supplier.
3. The Supplier connects a service to Production only after all tests and the dry run have passed, the onboarding file is complete and the Customer has approved Production in writing. The Supplier supports the Customer during the activation.
4. The Supplier makes all configuration changes on the Customer's request. The Customer does not change the configuration of the European Identity Hub itself.

---

## 7. Termination and Migration

1. Upon termination of the Agreement, the Customer's right to access and use the European Identity Hub ends on the end date. Obligations that by their nature survive termination remain in effect.
2. When the Customer moves its services to another broker, the services keep their ServiceUUID so that existing authorizations of users remain valid, provided that the other broker cooperates.
3. When the Customer moves its services from another broker to the European Identity Hub, or uses the European Identity Hub next to another broker for redundancy, the Supplier cooperates with the Customer and the other broker on the same basis.
4. After the end date, the Supplier sends a final report, a written confirmation and, on request, an export of the Customer's configuration.

---

## 8. Installation, Integration and Support

1. The Supplier configures the European Identity Hub on behalf of the Customer. The Customer is responsible for the integration of its own applications, including the installation and configuration of its own software.
2. The service levels, support hours and response times are set out in the European Identity Hub SLA. The service levels are at least those of the Trust Framework.
3. Support is provided during the term of the Agreement. Support, including support under the developer program, does not transfer responsibility for Customer-side implementations.
4. The Customer's users contact the Customer for help. The Customer contacts the Supplier.

---

## 9. Security

1. The Supplier applies appropriate technical and organizational security measures in line with industry standards and the Trust Framework. The Supplier maintains an ISO/IEC 27001:2022 certified information security management system and holds a SOC 2 Type II report, both verified by yearly independent audits. Data is encrypted at rest and in transit. The European Identity Hub is hosted within the European Economic Area.
2. Messages are signed, identifiers are encrypted, and all server-to-server traffic uses mutual TLS with PKIoverheid certificates.
3. The Customer keeps its private keys secure and never shares them with the Supplier.
4. The Customer notifies the Supplier without undue delay of any security incident related to the use of the European Identity Hub, including the loss or suspected exposure of a private key. The Supplier reports incidents in the network to the Scheme Operator as required by the Trust Framework.

---

## 10. Obligations of the Customer under the Trust Framework

The Customer complies with the obligations of a service provider under the Trust Framework. In particular, the Customer:

* keeps its Self-Declaration accurate and informs the Supplier of any change before it takes effect;
* chooses the level of assurance of each service on the basis of a risk analysis;
* requests only the attributes that its service needs, each with a specific purpose;
* keeps its certificates valid and its private keys secure;
* uses the eHerkenning and eIDAS names, logos and login buttons only in accordance with the communication rules of the Trust Framework and the toolkits that the Supplier provides;
* makes no statements about eIDAS during the login process;
* ensures that any reseller it works with meets the requirements of the Trust Framework for external sales channels;
* cooperates with requests for information from the Scheme Operator or the Supervisor.

Where the Supplier doubts or believes that the Customer no longer meets these obligations, the Supplier reports this to the Supervisor as required by the Trust Framework, and may suspend the affected services where there is an acute danger to the safe operation of the network.

---

## 11. Audit Support and Due Diligence

1. The Supplier publishes its certifications, policies and compliance documents in its trust center at [trust.simptel.com](https://trust.simptel.com) for the Customer's due diligence.
2. The Supplier supports the Customer and its auditor with information about the Supplier's part of the login chain, for example for a third-party memorandum (TPM). Confidential documents are shared only under a non-disclosure agreement. Reports of the Supplier's own suppliers are not shared.

---

## 12. Cessation by the Supplier

If the Supplier ceases to act as broker, the Supplier informs the Customer in writing without delay and follows its exit plan. Where another broker takes over the service, the Supplier informs the Customer of what changes. Where no successor takes over the service, the Supplier gives the Customer at least sixty (60) calendar days notice before the final service date and provides the configuration and migration information available for the Customer.

---

## 13. Intellectual Property

All intellectual property rights relating to the European Identity Hub remain exclusively with the Supplier. The Customer receives a non-exclusive, non-transferable right of use for the duration of the Agreement. No intellectual property rights relating to identity means, third-party identity providers or the eHerkenning and eIDAS marks are transferred.

---

## 14. Customization

The European Identity Hub is provided as a standard software-as-a-service offering. Any customization requires explicit written agreement.

---

## 15. Liability

1. The Supplier's total liability arising from or related to the European Identity Hub is limited to the fees paid by the Customer for the European Identity Hub in the twelve (12) months preceding the event giving rise to the claim.
2. Neither Party is liable for lost profits, or for indirect, special, consequential or punitive damages.
3. The Supplier is not liable for decisions or failures of authentication services, authorization registers or eIDAS identity providers, the legal validity or level of assurance of identity means, the Customer's configuration choices, or governance or supervisory decisions under the Trust Framework or the eIDAS Regulation.
4. These limitations do not apply in cases of intent or gross negligence.

---

## 16. Force Majeure

Neither Party is liable for failure caused by force majeure, including outages of third parties in the network and government measures. If force majeure continues for more than ninety (90) days, either Party may terminate the Agreement.

---

## 17. Confidentiality

Each Party keeps confidential all information designated as confidential or reasonably understood to be confidential. Confidentiality obligations survive termination for five (5) years, or longer if required by law.

---

## 18. Breach

In the event of misuse of the European Identity Hub or infringement of intellectual property rights, the Customer notifies the Supplier without undue delay and cooperates to prevent further harm.

---

## 19. Governing Law and Disputes

These Service-Specific Terms are governed exclusively by the laws of the Netherlands. The United Nations Convention on Contracts for the International Sale of Goods (CISG) and conflict-of-law rules are expressly excluded. The Parties shall attempt to resolve disputes amicably before initiating legal proceedings. Any dispute shall be submitted exclusively to the competent courts of 's-Hertogenbosch, the Netherlands. See also [Governing Law and Disputes](governing-law-and-disputes.md).
