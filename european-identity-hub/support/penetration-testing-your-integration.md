---
description: >-
  How to test the security of your own integration with the European Identity
  Hub, and how we guide you before, during and after the test.
---

# Penetration testing your integration

As a service provider, you may want to, or be required to, test the security of your own application and its connection to the European Identity Hub. We welcome this and guide you through it. This page sets out how to request a test, what you may test and how we support you.

{% hint style="info" %}
**Who is this for?** Your security officer, and the independent tester you hire.
{% endhint %}

{% hint style="warning" %}
**Always contact us first.** Don't start a penetration test that involves the European Identity Hub without our written confirmation of the scope and the test window. A test that we have not confirmed may be treated as an attack on the network.
{% endhint %}

## What you may test

| In scope after our confirmation | Not allowed |
| --- | --- |
| Your own application, including how it sends login requests and handles login results | Testing in production |
| Your connection to the European Identity Hub in **pre-production**: signatures, encryption, artifact resolution over mutual TLS, and the checks your application performs on login results | Denial-of-service, load or stress tests, unless we have agreed them with you and all other affected participants |
| Your own Service Provider Console account and your own OpenID provider | Attempts to access the data or configuration of other service providers |
| | Testing the systems of other participants in the eHerkenning network, such as authentication services and authorization registers |
| | Social engineering of our staff |

Our own platform is tested by independent specialists at least once a year and after every new interface release of the trust framework. See [Security, privacy and compliance](security-privacy-and-compliance.md).

## How to request a test

1. **Open a ticket** at **eid-support@simptel.com** at least **10 working days** before the planned start. Mark it _Penetration test request_.
2. **Include:**
   * the name of your organization, the OIN and the ServiceIDs concerned;
   * the name of the testing company and the contact person during the test;
   * the scope: the applications, addresses and test types;
   * the proposed test window, with dates and times;
   * the IP addresses the tester will use.
3. **We confirm the scope and the window in writing** in your ticket, or propose changes. Only test after this confirmation.

## How we guide you

* We advise you on a useful scope for your integration and point out what is not allowed.
* We tell you which pre-production settings, test login means and certificates you can use during the test.
* We arrange any approval that is needed from other participants in the network.
* We monitor the test window and stay available through your ticket.
* We help you interpret findings that concern your connection to the European Identity Hub.

## During the test

* Stay within the confirmed scope, window and IP addresses.
* Stop immediately and tell us in your ticket if you see unexpected behavior, access data that is not yours, or affect the availability of the service.
* Never use real personal data or production certificates and keys in the test.

## After the test

* Share the findings that concern the European Identity Hub with us within **5 working days** after the test, through your ticket. Report a vulnerability in our platform confidentially, as described in our [vulnerability disclosure policy](https://docs.simptel.com/legal/vulnerability-disclosure).
* Fix the findings in your own application, and test the fix in pre-production.
* Keep the report confidential. We treat the findings you share with us confidentially as well.

## Next steps

* [Security, privacy and compliance](security-privacy-and-compliance.md)
* [Test your connection and go live](../implementation/test-and-go-live.md)
