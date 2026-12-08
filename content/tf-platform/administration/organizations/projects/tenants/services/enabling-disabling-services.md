# Enable or disable services

You choose per tenant which TF Platform services are active.

## Before you start

* You have administrative permissions for the project.
* For a production tenant, test the change in a test tenant first.

## Enable a service

1. **Sign in** to the TF Platform Portal and choose your organization.
2. **Open Projects** from the sidebar and select **View Project**.
3. **Open the tenant** and go to **Services**.
4. **Enable** the service you need.
5. **Configure the service** for the tenant, as described in the documentation of that service.

## Disable a service

1. Make sure that no application in the tenant still uses the service.
2. Open the tenant and go to **Services**.
3. **Disable** the service and confirm.

{% hint style="warning" %}
When you disable a service, applications in the tenant can no longer use it. For example, disabling the Human Identity Hub stops sign-in for the users of that tenant.
{% endhint %}

## Related

* [Services](README.md)
* [Billing](../../../billing/README.md)
