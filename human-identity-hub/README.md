# Human Identity Hub

The Human Identity Hub is the TF Platform service that signs in the people who use your applications. It manages their accounts, verifies who they are with the authenticators you choose, and gives your applications a standard sign-in.

## What you can do with it

* **Sign users in** with passwords, email, phone, passkeys or one-time codes.
* **Connect external identity providers**, such as social accounts, enterprise identity providers and Dutch and European government logins.
* **Control enrollment and recovery**: how accounts are created, linked and recovered.
* **Manage sessions**: how long users stay signed in and when they must sign in again.

All settings are configured per tenant, so test and production can differ.

## Start here

| Topic | Guide |
| --- | --- |
| How the authentication service works | [Description](authentication-service/description.md) |
| Authenticators that TF Platform manages for you | [Internal authenticators](authentication-service/internal-authenticators/README.md) |
| Identity providers you connect | [External authenticators](authentication-service/external-authenticators.md) |
| Email, SMS and voice delivery | [Configuring an e-mail provider](integrations/configuring-an-e-mail-provider.md), [Configuring Twilio for SMS or voice](integrations/configuring-twilio-for-sms-or-voice.md) |
