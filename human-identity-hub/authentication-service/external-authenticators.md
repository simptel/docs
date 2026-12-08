# External authenticators

External authenticators are identity providers outside TF Platform that verify the user for you. The Human Identity Hub connects to them and gives your applications one consistent sign-in result, whichever provider the user chooses.

## Types of external authenticators

| Type | Providers | Typical use |
| --- | --- | --- |
| **Social identity providers** | Apple, Facebook, Google, Microsoft | Consumer applications. See [Social identity providers](social-identity-providers.md). |
| **Enterprise identity providers** | Microsoft Entra ID, Google Workspace, Okta | Employees and business users who sign in with their work account. |
| **Government identity providers** | eHerkenning and European login, through the European Identity Hub | People who act on behalf of an organization, also from other EU and EEA countries. DigiD and DigiD Machtigen are planned for the first half of 2027. |

## How it works

1. The user chooses an external authenticator on your sign-in page.
2. The provider verifies the user and sends the result to the Human Identity Hub.
3. The Human Identity Hub finds, creates or links the account, according to the tenant policy, and signs the user in to your application.

## Configure an external authenticator

External authenticators are configured per tenant, if the tenant policy allows it. For enterprise providers, you register TF Platform as an application in your own identity provider and enter its details in the tenant. For eHerkenning and European login, see [Use the European Identity Hub with TF Platform](https://docs.simptel.com/european-identity-hub/implementation/tf-platform). TF Platform gives your applications an OpenID Connect sign-in for these logins.

## Related

* [Internal authenticators](internal-authenticators/README.md)
* [Description](description.md)
