---
description: >-
  How to offer eHerkenning and European login in your applications through the
  Human Identity Hub of TF Platform.
---

# Use the eID Hub with TF Platform

If your applications use the **Human Identity Hub** of TF Platform for login, you don't build a SAML connection yourself. eHerkenning and European login are available in the Human Identity Hub as **external authenticators** (government identity providers). Simptel connects them to the eID Hub for you.

{% hint style="info" %}
**Who is this for?** Administrators of a TF Platform organization and tenant. For the screens of TF Platform, see the [TF Platform documentation](https://docs.simptel.com/console) and the [Human Identity Hub documentation](https://docs.simptel.com/human-identity-hub).
{% endhint %}

## What stays the same

You are still the **service provider** in the eHerkenning trust framework. Your organization is verified, your services are published in the service catalog under your organization, and the obligations in [Your obligations as a service provider](../get-started/your-obligations-as-a-service-provider.md) apply to you.

## What is different

| Topic | Your own SAML application | TF Platform |
| --- | --- | --- |
| SAML connection, metadata, artifact resolution | You build and run it | Simptel runs it as part of TF Platform |
| Login result | Your application checks the SAML result | The Human Identity Hub checks the result and passes the user to your application |
| Turning eHerkenning or European login on or off | In your application | As an external authenticator at tenant level, if your tenant policy allows it |

## Steps

1. **Onboard as a service provider.** Follow [Onboard as a service provider](../get-started/onboard-as-a-service-provider.md). In your request, say that you use TF Platform and give the name of your TF Platform organization and tenant.
2. **Publish your services.** Give us the details of each service as described in [Publish and manage services](../configure/publish-and-manage-services.md).
3. **Enable the external authenticator.** In the tenant of your Human Identity Hub, enable eHerkenning and, if your service qualifies, European login. Authenticators are configured at tenant level; see the [Human Identity Hub documentation](https://docs.simptel.com/human-identity-hub) for your tenant policy.
4. **Decide what users may do.** A successful login proves who is acting and for which organization. Set the roles and permissions in your application or in TF Platform.
5. **Test and go live.** Run the tests in [Test your connection and go live](test-and-go-live.md) with your pre-production tenant. We approve production after all tests pass.

## Related

* [What you can do with the eID Hub](../overview/what-you-can-do-with-the-eid-hub.md)
* [Enable European login](../configure/enable-european-login.md)
