# Social identity providers

Social identity providers let users sign in with an account they already have, such as an Apple, Facebook, Google or Microsoft account. The Human Identity Hub connects to the provider and gives your applications the same sign-in result as for any other authenticator.

## Supported providers

* Apple
* Facebook
* Google
* Microsoft

## How it works

1. The user selects the provider on your sign-in page.
2. The provider asks the user to sign in and to agree to share their basic profile.
3. The Human Identity Hub receives the result, finds or creates the account, and signs the user in.

Depending on the tenant policy, a social account can create a new account at first sign-in or be linked to an existing account.

## Configure a social identity provider

1. **Register an application** in the developer portal of the provider. Use the redirect address that TF Platform shows for your tenant.
2. **Copy the client ID and client secret** from the provider.
3. **Add the provider** as an external authenticator in your tenant and enter the client ID and secret.
4. **Test the sign-in** in a test tenant before you enable the provider in production.

For the steps on the side of the provider, follow its own documentation.

## Related

* [External authenticators](external-authenticators.md)
