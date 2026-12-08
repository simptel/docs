---
description: >-
  How to use the dashboard of the Service Provider Console to follow your
  logins, check that your services are published, and spot certificates that
  are about to expire.
---

# Monitor your logins, services and certificates

{% hint style="info" %}
**Who is this for?** Service owners and technical administrators.
{% endhint %}

## Before you start

* You are signed in and both verification statuses of your organization are **Approved**. See [Sign in to the Service Provider Console](sign-in-to-the-service-provider-console.md).

## Check your login figures

1. Open **Dashboard**.
2. Under **Activity Report**, select the month you want with **Select period**.
3. Read the three key figures:
   * **Successful logins** in the selected month.
   * **vs. previous month**, the change compared to the month before.
   * **Success rate** of logins in the selected month.
4. Use **Last 6 months** to see the trend in successful logins per month.
5. To find where logins come from, read the breakdowns **By login method** (eHerkenning and European Login), **By service**, **By client** and **By level of assurance**.

If the success rate drops or logins for a service stop, check the public availability page [simptel.statuspage.io](https://simptel.statuspage.io) first. If it shows no disruption, report the problem as described in [Get support and report incidents](../6.-support-and-service/get-support-and-report-incidents.md).

## Check that your services are published

1. On the **Dashboard**, go to **Service Catalog sync status**.
2. Check the summary, for example _13/13 services are synced_, and when it was last checked.
3. Check that each service shows **sync**.

If a service is not synced, wait for the next check. If it stays out of sync, open a ticket with the name of the service. For how changes reach the network catalog, see [Publish and manage services](../3.-services/publish-and-manage-services.md).

To see the published details of your services, open **Service Catalog** and select **View Service details** for a service.

## Spot certificates that are about to expire

1. On the **Dashboard**, under **Certificates**, read the number of **Active certificates** and **Expiring certificates**.
2. Select **View certificates**, or open **Certificates** in the side menu.
3. For each certificate, check **Valid until**. The console marks it **valid**, **expiring** or **expired**.
4. Check **Used by** to see how many clients and services depend on the certificate.

Start the renewal of an **expiring** certificate straight away. A certificate that expires while clients or services still use it stops your logins. See [Renew and replace certificates](../4.-certificates/renew-and-replace-certificates.md).

## Check your clients

1. Open **Clients**.
2. For each client, check its **Display Name**, **Request Binding** and **Response Binding** against the configuration of your application.

To change a client, open a ticket. See [Connect your application](../3.-services/connect-your-application.md).

## Related

* [Service Provider Console reference](service-provider-console-reference.md)
* [Service levels](../6.-support-and-service/service-levels.md)
