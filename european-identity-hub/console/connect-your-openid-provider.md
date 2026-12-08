---
description: >-
  How to connect your organization's own OpenID provider, so that your people
  sign in to the Service Provider Console for pre-production and production
  with their own work accounts.
---

# Connect your OpenID provider

Your people sign in to the Service Provider Console with the work accounts of your own organization. Signing in to the console is **only** possible through your own **OpenID Connect provider**: Microsoft Entra ID, Google, or any other provider that supports OpenID Connect. We configure it for you. There are no separate console passwords. You decide in your own provider who may sign in, and your own sign-in rules, such as multi-factor authentication, apply.

We connect your provider separately for **pre-production** and **production**, because each environment has its own console.

{% hint style="info" %}
**Who is this for?** The administrator of your organization's identity provider, together with your contract owner.
{% endhint %}

## Before you start

* Your onboarding request is open and you have a ticket number. See [Onboard as a service provider](../get-started/onboard-as-a-service-provider.md).
* Your identity provider supports **OpenID Connect** with the authorization code flow.
* You know which people in your organization need access to the console.

## What you need to provide

Provide these values for **each environment**. Use a separate application registration (client) in your provider for pre-production and for production.

| Value | What it is | Example |
| --- | --- | --- |
| **Provider** | Microsoft Entra ID, Google, or another OpenID Connect provider | Microsoft Entra ID |
| **Issuer or discovery URL** | The address of your provider's OpenID configuration | `https://login.example.com/.well-known/openid-configuration` |
| **Client ID** | The identifier of the application you registered for the console | `5f0c2b7e-1a3d-4c8e-9f21-7b6a0d4e3c19` |
| **Client credentials** | The client secret or other credentials of that application | Sent only through the secure document channel |
| **People with access** | Names and email addresses of the people who may sign in, and their role | Technical administrator, contract owner |

{% hint style="danger" %}
Never put a client secret in a ticket or an ordinary email. Send it only through the **secure document channel**, and replace it in your provider if it was exposed.
{% endhint %}

## Steps

1. **Ask us for the redirect addresses.** In your onboarding ticket, ask for the redirect (callback) addresses of the console for pre-production and production. We send them in your ticket.
2. **Register the console in your provider**, once for pre-production and once for production. Follow the documentation of your provider: [Register an application in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity-platform/quickstart-register-app), [OpenID Connect for Google](https://developers.google.com/identity/openid-connect/openid-connect), or the client registration guide of your other OpenID Connect provider. Use the redirect addresses from step 1 and allow the `openid`, `profile` and `email` scopes.
3. **Give access only to the people who need it.** Assign the people who may sign in to the application in your provider, and apply your multi-factor authentication policy to it.
4. **Send us the values** from the table above in your ticket. Send the client credentials only through the secure document channel.
5. **We connect your provider to the pre-production console** and confirm this in your ticket.
6. **Test the sign-in.** Sign in to the pre-production console with one of the people with access and check that **My Organizations** shows your organization. See [Sign in to the Service Provider Console](sign-in-to-the-service-provider-console.md).
7. **We connect your provider to the production console** after the pre-production test has passed, and confirm this in your ticket.

## Keep your connection working

* **Renew client secrets in time.** Send the new secret through the secure document channel at least two weeks before the old one expires, and tell us in a ticket when you have sent it.
* **Report changes** to your provider, such as a new issuer or client ID, in a ticket. We change the connection in pre-production first, and in production after you have tested it.
* **Remove access in your own provider** when someone leaves your organization or no longer needs the console. This takes effect at their next sign-in.

## Related

* [Sign in to the Service Provider Console](sign-in-to-the-service-provider-console.md)
* [About the Service Provider Console](README.md)
