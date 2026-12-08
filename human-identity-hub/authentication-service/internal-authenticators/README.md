# Internal authenticators

Internal authenticators are the sign-in methods that the Human Identity Hub manages itself. You enable and configure each one per tenant; none are active by default.

| Authenticator | What the user does | Guide |
| --- | --- | --- |
| **Password** | Enters a password they chose | [Password](password.md) |
| **Email** | Confirms a code or link sent to their email address | [Email-based authentication](email-based-authentication.md) |
| **Phone** | Confirms a code sent by SMS or voice call | [Phone-based authentication](phone-based-authentication.md) |
| **Passkeys** | Confirms with their device, for example with a fingerprint, face or PIN | [Passkeys](passkeys.md) |
| **TOTP** | Enters a one-time code from an authenticator app | See [Description](../description.md) |

Combine authenticators to require more than one factor, for example a password and a passkey.

## Related

* [External authenticators](../external-authenticators.md)
