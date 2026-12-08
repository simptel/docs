---
description: >-
  Which versions of the trust framework interface and which login methods the
  European Identity Hub supports now, and which are planned.
---

# Supported specifications and login methods

This page lists the interface versions and login methods that the European Identity Hub supports. **Available** means that you can use it in pre-production and production today. **Planned** means that it is on our roadmap and not yet available. We announce planned items in your ticket and in these guides when they become available.

## Interface versions

The European Identity Hub implements the interface of the [Electronic Access Services Trust Framework (eTD)](https://afsprakenstelsel.etoegang.nl/). The most recent version of the trust framework is always published at [afsprakenstelsel.etoegang.nl](https://afsprakenstelsel.etoegang.nl/).

| Interface version | Status | Notes |
| --- | --- | --- |
| **1.13** | Available | Our broker metadata, the service catalog and all guides use version 1.13. |
| **1.15** | Planned, target first half of 2027 | Adds DigiD and DigiD Machtigen to the European Identity Hub. Support follows once version 1.15 is part of a trust framework release. We will announce the migration plan and the dates in your ticket. You test the new version in pre-production before it reaches production. |

When a new interface version is released, we keep supporting the previous version for as long as the trust framework requires for migration.

## SAML bindings and transport security

| Direction | Supported bindings |
| --- | --- |
| Requests from your application to the European Identity Hub | HTTP-POST, HTTP-Redirect and SOAP |
| Responses from the European Identity Hub to your application | HTTP-Artifact, resolved over SOAP |

All server-to-server traffic, such as artifact resolution, uses **mutual TLS (mTLS)** with PKIoverheid certificates. Messages are signed with RSA-SHA256, and identifiers are encrypted for your encryption certificate.

## Login methods

| Login method | For | Standard | Status | Guide |
| --- | --- | --- | --- | --- |
| **eHerkenning** | Users who act on behalf of an organization | SAML 2.0, eTD interface | Available | [Enable eHerkenning](../configure/enable-eherkenning.md) |
| **European login** | Users from other EU and EEA countries who act on behalf of an organization | eIDAS 1.0, through the Dutch eIDAS connection | Available | [Enable European login](../configure/enable-european-login.md) |
| **DigiD** | Dutch citizens who act for themselves | DigiD | Planned with interface 1.15, target first half of 2027 | None yet |
| **DigiD Machtigen** | People who act on behalf of a Dutch citizen | DigiD Machtigen | Planned with interface 1.15, target first half of 2027 | None yet |
| **EU Digital Identity Wallet** | Citizens and residents of the EU with a European wallet | eIDAS 2.0 | Planned | None yet |

{% hint style="info" %}
**European login is not the European Commission's "EU Login".** In these guides, _European login_ means login with a recognized login means from another EU or EEA country under eIDAS 1.0. See [About European login](../overview/about-european-login.md).
{% endhint %}

{% hint style="warning" %}
Services that require the citizen service number (BSN) are not yet supported. Support for the BSN is on our roadmap.
{% endhint %}

## Interested in a planned method?

Tell us in a ticket at **eid-support@simptel.com** which planned method you need and for which service. We use your request to plan the roadmap and contact you when the method is available for testing in pre-production.

## Next steps

* [What you can do with the European Identity Hub](../overview/what-you-can-do-with-the-eid-hub.md)
* [Choose your implementation](../implementation/README.md)
