---
description: >-
  How to sign in to the Service Provider Console and choose the organization
  you work for.
---

# Sign in to the Service Provider Console

{% hint style="info" %}
**Who is this for?** Anyone in your organization who has an account for the Service Provider Console.
{% endhint %}

## Before you start

You sign in to the console **only** with your organization's own OpenID Connect provider, such as Microsoft Entra ID, Google or another OpenID Connect provider that we have configured for you.


* Your organization's OpenID provider is connected to the console for the environment you want to work in. See [Connect your OpenID provider](connect-your-openid-provider.md).
* Your identity provider administrator has given you access to the console application. Ask them if you don't have access.
* You know the address of the console. The test environment has its own console address, so check that you open the console for the environment you want to work in.

## Sign in

1. Open the start page of the Service Provider Console.
2. Select **Login**.
3. Sign in on the sign-in page of your organization's identity provider with your work account. Complete the extra verification step if you are asked for one.
4. After you sign in, the console shows **My Organizations**.

## Choose your organization

1. On **My Organizations**, find the organization you want to work for. Each card shows the organization name, its OIN and its **Self-Declaration** and **KYB** status.
2. Select **View details**.
   * If both statuses are **Approved**, the console opens the **Dashboard** of that organization.
   * If a status is not yet **Approved**, the console opens **Verification status**. See [Check your verification status](../get-started/check-your-verification-status.md).

## Switch to another organization

If you work for more than one organization:

1. Open the side menu.
2. Select **Change organization**.
3. Choose the other organization.

## If you can't sign in

* Check that you opened the console for the right environment.
* If your identity provider refuses the sign-in, ask your identity provider administrator to check your access to the console application.
* If you can sign in but don't see your organization, contact support at **eid-support@simptel.com** and mention the organization name and OIN.

## Next steps

* [Monitor your logins, services and certificates](monitor-your-logins-services-and-certificates.md)
* [Service Provider Console reference](../reference/service-provider-console-reference.md)
