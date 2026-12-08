# About European login

European login lets users from other EU and EEA countries log in to your Dutch online service with a login means from **their own country**. European login is also known as **eIDAS**: it is based on the European eIDAS Regulation (EU) No 910/2014, which makes national login means recognized across borders.

{% hint style="warning" %}
**European login is not "EU Login".** _EU Login_ is the European Commission's own account service for its applications. The European Identity Hub doesn't support EU Login. If someone asks you to "enable EU Login", check which one they mean.
{% endhint %}

## Who uses it

* **Users:** people from other European countries who log in on behalf of an organization, for example a Belgian or German company applying for a Dutch permit.
* **Service providers:** Dutch organizations with a public task. These organizations are generally required to accept recognized European login means for services that need a substantial or high level of assurance.

{% hint style="info" %}
**Currently available for organizations.** Through the European Identity Hub, European login is currently available for users who log in on behalf of an organization. Contact us if you also need to serve individuals.
{% endhint %}

## How it works

European login uses the **same connection** as eHerkenning. You don't need a second integration.

1. The user selects the **European login** button on your website.
2. The European Identity Hub sends the user to the Dutch eIDAS connection.
3. The user selects their country and logs in with a login means from that country.
4. Their country sends the result back through the Dutch eIDAS connection and the European Identity Hub.
5. Your application receives the identifier of the organization and, if requested, extra data.

The data comes **only from the user's own country**. Data from Dutch registers is never added.

## Levels of assurance

The level of assurance of your service determines which European login means are accepted.

| Your service's level | Required eIDAS level |
| -------------------- | -------------------- |
| EH2+                 | Low                  |
| EH3                  | Substantial          |
| EH4                  | High                 |

You can't set a different level for European users on the same service.

## What you need

* Your organization is an administrative body under Article 1:1 of the General Administrative Law Act (Awb).
* Your service is not a portal service and runs on the web, not in a native app.
* Your login page has a **separate** European login button with the EU flag next to it.
* You don't show your own country list. Only the eIDAS connection shows the country selection.

## What is outside our control

Which countries and login means are available, the screens users see in their own country, and the data a country sends are not controlled by Simptel or by you. Optional data, such as a registration number, can differ per country.

## Get started

* <a href="../configure/enable-european-login.md" target="_blank">Enable European login</a>
* <a href="../configure/request-additional-attributes.md" target="_blank">Request additional attributes</a>

For general information, see [eherkenning.nl: Clients in Europe](https://www.eherkenning.nl/en/service-providers/clients-in-europe-eidas).

## Next steps

* [Enable European login](../configure/enable-european-login.md)
