# Renew and replace certificates

This guide explains how to keep track of your certificates, renew them in time, and replace them in a planned order that is designed to keep logins working. It also explains what to do when a private key is exposed.

{% hint style="info" %}
**Who is this for?** Technical administrators and service owners who are responsible for your organization's certificates.
{% endhint %}

{% hint style="warning" %}
**You are responsible for the expiry dates of your own certificates.** Don't rely on a reminder from us. If a certificate expires before it has been replaced, users can't log in to your service until a valid certificate is in place.
{% endhint %}

## Which certificate is which

| Certificate                          | Owner   | Used for                                                                  | What happens when it expires                                                                                                            |
| ------------------------------------ | ------- | ------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| **Your signing certificate**         | You     | Signing your login requests and metadata                                  | We reject every request. Nobody can log in.                                                                                             |
| **Your encryption certificate**      | You     | Decrypting user data sent to you. It is published in the service catalog. | Participants may not use an expired certificate. Logins don't produce a usable result.                                                  |
| **Your TLS client certificate**      | You     | The secure server-to-server connection during login                       | The connection fails. Nobody can log in.                                                                                                |
| **Our signing and TLS certificates** | Simptel | Signing login results and securing our endpoints                          | We replace these ourselves. See [When we replace our certificates](renew-and-replace-certificates.md#when-we-replace-our-certificates). |

Your public website certificate (the one browsers see) is not part of this process. You replace it on your own.

## Your responsibilities

* Keep an up-to-date list of your certificates (see the template below).
* Name a responsible team and a deputy, not just one person.
* Keep the shared mailbox that you gave us working.
* Keep your registration and authorized persons at your certificate provider up to date. An expired registration is a common cause of delay.

## Certificate list template

Keep one row per certificate and per environment.

| Field                                          | Example                                                                                                                                 |
| ---------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| Label                                          | `dv-encryption-prod-2025`                                                                                                               |
| Purpose                                        | Encryption                                                                                                                              |
| Environment                                    | Production                                                                                                                              |
| Service(s)                                     | `urn:etoegang:DV:00000001123456789000:services:1`                                                                                       |
| Organization and OIN                           | Example B.V., `00000001123456789000`                                                                                                    |
| Hierarchy and provider                         | G1 Private Services Server, provider name                                                                                               |
| Serial number and SHA-256 fingerprint          | From <a href="request-a-pkioverheid-certificate.md#step-6-check-the-issued-certificate" target="_blank">step 6</a> of the request guide |
| Valid from / valid until                       | September 30, 2025 / September 30, 2027                                                                                                 |
| End date of the hierarchy                      | November 2028 (G1 and G3)                                                                                                               |
| Where the key is stored and who looks after it | Application key store, platform team                                                                                                    |
| Responsible team and deputy                    | Service owner, IT operations lead                                                                                                       |
| Authorized person at the provider              | Certificate manager                                                                                                                     |
| Published in                                   | Service catalog entry, your metadata                                                                                                    |
| Start renewal on                               | July 1, 2027                                                                                                                            |
| Last ticket number                             | Not applicable                                                                                                                           |
| Status                                         | Active / overlap / retired / revoked                                                                                                    |

### Check an expiry date

```bash
openssl x509 -in dv-encryption.crt -noout -enddate
openssl x509 -in dv-encryption.crt -noout -checkend 7776000
```

The second command prints `Certificate will expire` and ends with exit code 1 if the certificate expires within 90 days. You can run it as a scheduled job and raise an alert on exit code 1.

## When to start

The trust framework sets no deadline for renewal, so plan backwards from the expiry date. Allow time for:

* your provider to issue the new certificate, including any renewal of your registration
* a rehearsal in pre-production
* up to **2 working days** for us to publish a catalog change, plus up to **2 hours** for the network to load it
* an overlap period in which the old and new certificates are both active
* one failed attempt

{% hint style="success" %}
**Our advice: start about 90 days before the expiry date.** This is guidance, not a guarantee.
{% endhint %}

### Example timeline

All dates are examples. The old certificates expire on September 30, 2027.

| Date (2027)    | Action                                                                                                 | Who                     |
| -------------- | ------------------------------------------------------------------------------------------------------ | ----------------------- |
| July 1         | Review your certificate list, check your provider registration, and open a ticket to plan the rollover | You                     |
| July 5 to 9       | Create new keys and CSRs, and order the certificates                                                   | You                     |
| By July 23     | Receive and check the new certificates                                                                 | You                     |
| July 26        | Pre-production: request step 1 (add the new certificates)                                              | You                     |
| August 2 to 6     | Pre-production: rehearse all four steps                                                                | You and Simptel         |
| August 9       | Production: request step 1                                                                             | You                     |
| By August 11   | New certificates published. Step 2: check the network catalog and wait 2 hours                         | Simptel, then you       |
| August 16      | Step 3: switch to the new signing and TLS client certificates at the agreed time                       | You, Simptel confirms   |
| August 16 to 31   | Overlap: both certificates active                                                                      | You                     |
| September 1    | Step 4: request removal of the old certificates                                                        | You                     |
| By September 3 | Old certificates removed                                                                               | Simptel, then you check |
| September 30   | Old certificates expire, about four weeks after the rollover is complete                               | Not applicable           |

## Before you begin

Make sure that:

* You have new certificates that you have checked as described in <a href="request-a-pkioverheid-certificate.md" target="_blank">Request a PKIoverheid certificate</a>, with keys that have never been used elsewhere.
* Your application can hold two decryption keys at the same time, and can be told which signing key to use.
* The person who opens the ticket is an authorized contact from onboarding.

## Planned rollover in four steps

You request each step manually. We register and remove certificates for you. Rehearse all four steps in pre-production before you do them in production. Use **one ticket per step**. Each ticket includes:

* the step you are requesting and the environment
* the services affected (ServiceIDs)
* the purpose and SHA-256 fingerprint of the old certificate
* the new public certificate (PEM), its purpose and its fingerprint
* your updated metadata, signed with a key that we already trust
* the date and time you want the change, and a contact person who is available at that time

### Step 1: Add the new certificates next to the old ones

1. Install the new decryption key in your application **in addition to** the old one.
2. Send us signed metadata that lists both the old and the new certificates.
3. We check the new certificates, set them up, and add the new encryption certificate to your service catalog entry.

Nothing changes for your users yet. We confirm in your ticket when both certificates are active.

### Step 2: Wait until the network has loaded the change

1. Check the network catalog (see <a href="../../#how-changes-reach-the-eherkenning-network" target="_blank">How changes reach the network</a>) and confirm that your entry lists **both** encryption certificates.
2. Wait 2 more hours.
3. Check that logins still work and that your application can decrypt with either key.

Don't continue until this check passes.

### Step 3: Switch to the new signing and TLS client certificates

At the agreed time, configure your application to sign with the new key and to present the new TLS client certificate. Complete one login. We confirm in your ticket that requests signed with the new key are accepted.

If a request is rejected, switch back to the old key straight away. It is still registered. Then report the problem in your ticket.

### Step 4: Remove the old certificates

After the overlap period, send us signed metadata that lists only the new certificates, and ask us to remove the old ones. We remove them from your setup and from your service catalog entry.

Check that the network catalog shows only the new encryption certificate, and that a login works. The rollover is now complete. Mark the old certificate as _retired_ in your list.

### When to remove the old private key

Participants load catalog changes at different moments within 2 hours. Keep **both** private keys installed until:

* at least 2 hours after the network catalog shows only the new certificate, and
* no login that started before that moment is still in progress.

Only then remove the old private key from your systems, following your own procedure for destroying keys.

## Undoing a step

| After                                 | You can undo it by                                                                                        |
| ------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| Step 1 or 2                           | Asking us to remove the new certificate. Nothing else changes.                                            |
| Step 3                                | Switching back to the old key, as long as the old certificate is still registered, valid and not revoked. |
| Step 4, or after expiry or revocation | You can't. Adding a certificate again starts a new step 1.                                                |

## Emergency replacement after a key is exposed

Use this route when a private key has been exposed, lost, or sent to anyone.

1. **Stop using the key.** Never reuse an exposed key, not even temporarily.
2. **Ask your certificate provider to revoke the certificate.** Only you can request this. We can't do it for you.
3. **Tell us straight away** through the urgent contact route and a ticket marked _key compromise_. The terms of use require you to report this immediately.
4. **Create a new key and CSR and order a new certificate.** See <a href="request-a-pkioverheid-certificate.md" target="_blank">Request a PKIoverheid certificate</a>.
5. **We remove the exposed certificate** and set up the new one as soon as it passes our checks. For an encryption certificate, the normal publication stages still apply. There is no faster route in the trust framework.
6. **Assess the impact** in your own incident process. An exposed encryption key can reveal user data that was encrypted for it.

{% hint style="warning" %}
Expect an interruption on this route. Once the certificate is revoked, logins fail until the new certificate is active in the network.
{% endhint %}

If the time left before a certificate expires is shorter than the planned rollover needs, say so in your ticket and use the urgent contact route. We will prioritize your request as far as we can, but we can't guarantee that there will be no interruption.

## When we replace our certificates

When we replace our own signing or TLS certificates, we tell you in advance and send you new broker metadata. During the overlap period, it contains both the old and the new certificate.

* Load the new metadata before the date we announce.
* Accept signatures made with any valid certificate in the metadata.

If you don't update the metadata, your application can't check our messages and users can't log in.

## Records to keep

Keep your certificate list with its history, the tickets for each step, the results of your checks, and, after an emergency, the revocation confirmation from your provider.

## Next steps

* [Monitor your logins, services and certificates](../console/monitor-your-logins-services-and-certificates.md)
