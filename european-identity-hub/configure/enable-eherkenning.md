---
description: >-
  How to enable eHerkenning login for your service, from choosing the level of
  assurance to the first production login.
---

# Enable eHerkenning

This guide takes you through the steps to let users log in to your service with **eHerkenning**, on behalf of their organization. Every step goes through **pre-production** first. We set up each step for you and support you up to the first production login.

{% hint style="info" %}
**Who is this for?** The service owner, who decides on the level of assurance and the data you need, and the technical administrator, who connects your application.
{% endhint %}

## Before you start

* Your onboarding is _approved for pre-production_. See [Onboard as a service provider](../get-started/onboard-as-a-service-provider.md).
* You have PKIoverheid certificates for signing, encryption and TLS, separately for pre-production and production. See [Request a PKIoverheid certificate](request-a-pkioverheid-certificate.md).
* Your people can sign in to the Service Provider Console with your own OpenID provider. See [Connect your OpenID provider](../console/connect-your-openid-provider.md).

## What the user experiences

1. The user selects the **eHerkenning** button on your login page.
2. The European Identity Hub shows the selection page, where the user chooses their eHerkenning provider. The user can save this choice for next time.
3. The user logs in with their eHerkenning login means.
4. The authorization register checks that the user has an authorization for your service on behalf of their organization.
5. The user returns to your service, and your application receives the result: the represented organization, the level of assurance and any attributes you requested.

## Steps

### Step 1: Choose the level of assurance

Choose the level of assurance for your service: **EH2+**, **EH3** or **EH4**. Base it on a risk analysis of your service. The assurance level decision aid of Logius helps you choose. See [Your obligations as a service provider](../get-started/your-obligations-as-a-service-provider.md).

### Step 2: Choose your implementation

Decide how your application connects: your own SAML application, Keycloak or TF Platform. See [Choose your implementation](../implementation/README.md).

### Step 3: Publish your service in pre-production

Request your service in the service catalog of pre-production, with its name, description, level of assurance, web addresses and the attributes you need. We set it up and publish it to the test network. See [Publish and manage services](publish-and-manage-services.md) and [Request additional attributes](request-additional-attributes.md).

### Step 4: Connect your application in pre-production

Configure your application with our broker metadata, your ServiceID and your pre-production certificates, as described in the guide for your implementation. Send us your pre-production metadata in your ticket.

### Step 5: Add the eHerkenning button

Add an eHerkenning login button to your login page. We give you the communication manual and the toolkit of eHerkenning, with the eHerkenning logo, the assurance level badges and the login buttons, and we advise you on the mandatory and optional brand guidelines. Use only these logos, buttons and standard texts, and follow the [communication rules of the trust framework](https://afsprakenstelsel.etoegang.nl/Startpagina/as/communicatie). Users choose their eHerkenning provider on the standard selection page that we show. Tell your users at which level of assurance they log in, so that they can arrange the right login means.

### Step 6: Test in pre-production

Run all eHerkenning tests together with us. See [Test your connection and go live](../implementation/test-and-go-live.md). We help you solve failed tests and review your results.

### Step 7: Go live

Request production in a new ticket, with your production metadata and certificates and your written approval. We publish your service in the production catalog, set up production and plan the activation moment with you. See [Test your connection and go live](../implementation/test-and-go-live.md#go-live).

### Step 8: Tell your users

Wait at least **2 hours** after your service appears in the network catalog. Then tell your users that they can log in. Users need an **authorization** for your service, registered by an administrator of their own organization at their authorization register. Explain this in your user communication.

## Related

* [About eHerkenning](../overview/about-eherkenning.md)
* [Enable European login](enable-european-login.md), to also let users from other EU and EEA countries log in
* [Troubleshoot login problems](../support/troubleshoot-login-problems.md)
