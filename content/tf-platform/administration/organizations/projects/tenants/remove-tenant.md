# Remove tenant

Removing a tenant permanently deletes the tenant and everything in it, including its users, configuration, services and custom domains. Applications that use the tenant can no longer sign users in.

{% hint style="warning" %}
Removing a tenant can't be undone from the console. Contact support straight away if you removed a tenant by mistake.
{% endhint %}

## Before you start

* Make sure that no application or user still depends on the tenant.
* Export any data that you need to keep.
* Remove custom domains from your DNS, or point them to another tenant. See [Remove custom domain](domains/remove-custom-domain.md).
* Make sure that you have administrative permissions for the project.
* Tell the people who work with the tenant about the removal.

## Steps

1. **Sign in** to the TF Platform Portal and choose your organization.
2. **Open Projects** from the sidebar and select **View Project** for the project that contains the tenant.
3. **Open Tenants** and find the tenant you want to remove.
4. **Select Remove** in the menu next to the tenant.
5. **Confirm the removal.** Read the warning and confirm that you want to remove the tenant.

## Related

* [Tenants](README.md)
* [Delete project](../delete-project.md): a project can only be deleted after all its tenants have been removed.
