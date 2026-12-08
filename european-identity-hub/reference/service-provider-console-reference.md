---
description: >-
  Reference of the pages, fields and statuses in the Service Provider Console.
---

# Service Provider Console reference

This page describes every page of the Service Provider Console. For tasks, see the [how-to guides](../console/README.md#guides-in-this-section).

## General

| Item | Description |
| --- | --- |
| **Start page** | Shows **Welcome to the Service Provider Console**, a short description of **Service Catalog** and **Client Management**, and the **Login** button. |
| **Sign-in** | Through your organization's own OpenID provider, connected separately for pre-production and production. |
| **Header** | **Theme** setting, **Notifications** and the profile menu. |
| **Side menu** | **Dashboard**, **Service Catalog**, **Clients**, **Certificates**, **Support** and **Change organization**. |

## My Organizations

Lists every organization your account has access to.

| Field | Description |
| --- | --- |
| Organization name | Legal name of the service provider |
| OIN | Organization identification number |
| **Self-Declaration** | Status of the check of your self-declaration |
| **KYB** | Status of our know-your-business check of your organization |
| **View details** | Opens the dashboard, or **Verification status** while a check is not approved |

## Verification statuses

| Status | Meaning |
| --- | --- |
| **Pending** | The check is in progress. |
| **Approved** | The check passed. |
| **Rejected** | The check failed. The reason is in your ticket. |

The dashboard is available only when both **Self-Declaration** and **KYB** are **Approved**. Until then, **Verification status** shows **Verification in progress**, the status of each check, **Contact support** and **Back to My Organizations**.

## Dashboard

| Element | Description |
| --- | --- |
| **Select period** | The month that the activity report shows |
| **Successful logins** | Number of successful logins in the selected month |
| **vs. previous month** | Change compared to the previous month |
| **Success rate** | Success rate of logins in the selected month |
| **Last 6 months** | Successful logins per month for the last 6 months |
| **By login method** | Logins per login method: **eHerkenning** and **European Login** |
| **Certificates** | Number of **Active certificates** and **Expiring certificates**, with a link to **View certificates** |
| **By service** | Logins per service |
| **By client** | Logins per client |
| **By level of assurance** | Logins per level of assurance |
| **Service Catalog sync status** | Number of services synced with the service catalog, the time of the last check, and the status per service (**sync**) |

## Service Catalog

Lists the services registered for your organization. You can search the list.

| Column | Description |
| --- | --- |
| **Service Name** | Name of the service as published |
| **Description** | Description of the service as published |
| **Level of Assurance** | Level of assurance of the service, for example LOA2, LOA2+, LOA3 or LOA4 |
| **Enabled services** | Services that are enabled |
| **Actions** | **View Service details** |

## Clients

Lists the client configurations of your organization: metadata, certificates and endpoint registrations. You can search the list.

| Column | Description |
| --- | --- |
| **Display Name** | Name of the client |
| **Request Binding** | SAML bindings the client uses to send requests, for example HTTP-POST, HTTP-Redirect and HTTP-Artifact |
| **Response Binding** | SAML binding through which the client receives responses, for example HTTP-Artifact |
| **Actions** | Actions for the client |

## Certificates

Lists the certificates of your organization. You can search the list. The page links to our preferred partner PKIpartners for a new certificate.

| Column | Description |
| --- | --- |
| **Certificate** | Name of the certificate |
| **Government PKI?** | **Yes** for a PKIoverheid certificate, **No** otherwise |
| **Valid from** | Start of the validity period |
| **Valid until** | End of the validity period, marked **valid**, **expiring** or **expired** |
| **Used by** | Number of clients and services that use the certificate |
| **Actions** | **View Public key** |

## Support

| Element | Description |
| --- | --- |
| **Organization details** | Organization name, UUID, OIN, Chamber of Commerce number, URL, self-declaration status and KYB status |
| **Read documentation** | Opens these guides |
| **View quick links** | Quick links |
| **Request to update details** | Sends us a request to change your organization details |
| **Request to remove organization** | Sends us a request to remove your organization and end your services |

## Next steps

* [Connect your OpenID provider](../console/connect-your-openid-provider.md)
* [Sign in to the Service Provider Console](../console/sign-in-to-the-service-provider-console.md)
