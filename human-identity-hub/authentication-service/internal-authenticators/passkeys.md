# Passkeys

Passkeys let users sign in without a password. A passkey is a cryptographic key pair, based on the FIDO2 and WebAuthn standards, that is stored on the user's device or in their password manager. The user confirms the sign-in with their device, for example with a fingerprint, face recognition or a PIN.

## Why use passkeys

* **Phishing-resistant:** a passkey only works on the website it was created for.
* **Nothing to remember:** users don't need to remember or type a password.
* **No shared secret:** the private key never leaves the user's device, so it can't leak from a server.

## How it works

1. **Enrollment:** after signing in, or during self-registration, the user creates a passkey. The device creates the key pair and sends only the public key to the Human Identity Hub.
2. **Sign-in:** the user chooses to sign in with a passkey and confirms on their device. The device signs a challenge, and the Human Identity Hub checks the signature with the public key.
3. **Lifecycle:** users can add more passkeys, for example for a second device, and remove passkeys they no longer use.

## Configure passkeys

Passkeys are configured per tenant. Enable passkeys for the tenant, then choose whether users may use passkeys as their only authenticator or in addition to another authenticator.

{% hint style="info" %}
Ask users to register at least two passkeys, or a passkey and another authenticator, so that they can still sign in when they lose a device.
{% endhint %}

## Related

* [Internal authenticators](README.md)
* [Description](../description.md)
