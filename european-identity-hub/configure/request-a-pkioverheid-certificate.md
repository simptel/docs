# Request a PKIoverheid certificate

For the rules of PKIoverheid and the current list of certificate providers, always check [PKIoverheid at Logius](https://www.logius.nl/onze-dienstverlening/toegang/pkioverheid).

This guide explains how to create a private key and a certificate signing request (CSR), order a PKIoverheid certificate, check it, and send the public certificate to us.

{% hint style="info" %}
**Who is this for?** Technical administrators who order and install certificates for your organization.
{% endhint %}

## Who does what

* **You order the certificate** from a PKIoverheid certificate provider. The European Identity Hub doesn't order certificates or create CSRs for you.
* **The certificate belongs to your organization.** It carries your legal name and your OIN, not Simptel's.
* **You keep the private key.** We never create, receive, store or keep a copy of your private key.

{% hint style="danger" %}
Never share your private key or its passphrase with anyone: not with us, not with your certificate provider, and not in a ticket or email. You only ever send the CSR to your provider and the public certificate to us.
{% endhint %}

## From key to working certificate

| Step                        | Who                        | Result                                                       |
| --------------------------- | -------------------------- | ------------------------------------------------------------ |
| 1. Create a key             | You, on a secure computer  | A private key that only you have                             |
| 2. Create a CSR             | You, on the same computer  | A request file with your public key and organization details |
| 3. Issue the certificate    | Your certificate provider  | A public certificate                                         |
| 4. Install the certificate  | You, in your own systems   | Your application can sign and decrypt                        |
| 5. Register the certificate | Simptel, after your ticket | Other participants in the network can use your certificate   |

An issued certificate only works in the network after step 5.

## Where to order

We partner with **PKIpartners** for PKIoverheid certificates and recommend them for their service: they help you choose the right certificates for eHerkenning and guide you through ordering and renewal. The **Certificates** page of the Service Provider Console links to PKIpartners.

You are free to order from any provider that [Logius lists as a PKIoverheid certificate provider](https://www.logius.nl/onze-dienstverlening/toegang/pkioverheid). Ordering usually takes three steps:

1. Register your organization once as a customer of the provider.
2. Appoint one or more people who may request and manage certificates.
3. Order the certificate in the provider's portal.

Documents, prices and delivery times differ per provider. See [Requesting a PKIoverheid certificate](https://www.logius.nl/onze-dienstverlening/toegang/pkioverheid/pkioverheidcertificaat-aanvragen) on the Logius website.

## Which certificates you need

| Purpose        | What it is used for                                                   | Requirements                                                                                         |
| -------------- | --------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| **Signing**    | Signing your login requests and your metadata                         | PKIoverheid certificate with an RSA key of at least 2048 bits that allows digital signatures         |
| **Encryption** | Decrypting the user data that is sent to you                          | PKIoverheid certificate that allows key encipherment. It is published in your service catalog entry. |
| **TLS client** | The secure server-to-server connection used during login (mutual TLS) | PKIoverheid certificate that allows TLS client authentication                                        |

Keep in mind:

* **Using TF Platform?** You need the same certificates. You add them to your TF Platform tenant yourself, preferably with a key pair and CSR generated in TF Platform; see [Use the European Identity Hub with TF Platform](../implementation/tf-platform.md).
* **Use separate signing and encryption certificates**, unless we confirm in writing that one certificate may be used for both.
* **Pre-production also needs real PKIoverheid certificates.** PKIoverheid TEST certificates are not accepted in the test network.
* **Use a separate key pair for each environment.** Never use a production private key in pre-production.
* **Ask us which certificate types we accept before you order.** This prevents you from ordering the wrong product.

{% hint style="warning" %}
**G1 and G3 certificates stop working after November 2028.** Logius has announced that organizations must move to the new G4 generation. A certificate on the old hierarchy can't be used after its root ends. Plan your move to G4 in time. See [Wees voorbereid: de nieuwe generatie PKIoverheidcertificaten](https://www.logius.nl/domeinen/toegang/pkioverheid/wees-voorbereid-de-nieuwe-generatie-pkioverheidcertificaten-komen-eraan).
{% endhint %}

### Key size

The trust framework requires an RSA key of at least 2048 bits. The Dutch National Cyber Security Centre (NCSC) rates keys of 3072 bits or more higher, so the examples below use 3072 bits. Check that your certificate provider and your own software support the key size you choose.

## Before you begin

Make sure that you have:

* A computer that you control, preferably not connected to a network, with full-disk encryption and **OpenSSL 3** installed.
* Permission from your organization to request certificates from your provider.
* Your legal name exactly as registered, and your OIN.
* A secure place to store the passphrase, such as your organization's password manager.

## Step 1: Prepare a protected folder

On your offline computer, run:

```bash
umask 077
mkdir pkioverheid-dv-signing && cd pkioverheid-dv-signing
openssl version -a
```

New files can now only be read by your user account. Save the version output with your records.

The examples in this guide use the file name `dv-signing` for a signing certificate. Use your own names consistently, for example `dv-encryption` for an encryption certificate.

## Step 2: Create the private key

```bash
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:3072 -aes-256-cbc -out dv-signing.key
chmod 600 dv-signing.key
```

OpenSSL asks for a passphrase twice. Don't type the passphrase on the command line or in a script. Store it separately from the key file.

Check that the key is valid:

```bash
openssl pkey -in dv-signing.key -noout -check
```

The result should be `Key is valid`.

{% hint style="info" %}
Always create the key in this separate step. If you run `openssl req -new` without an existing key, OpenSSL silently creates a 2048-bit key instead.
{% endhint %}

## Step 3: Describe your organization in a configuration file

Create a file called `csr.cnf`. Replace the example values with your own:

```ini
[ req ]
prompt             = no
utf8               = yes
string_mask        = utf8only
default_md         = sha256
distinguished_name = dn

[ dn ]
C            = NL
O            = Example B.V.
CN           = Example B.V. eHerkenning signing
serialNumber = 00000001123456789000
# organizationIdentifier = <value from your provider, for G4 certificates>
```

| Field                    | Meaning                                                              | Example                            |
| ------------------------ | -------------------------------------------------------------------- | ---------------------------------- |
| `C`                      | Country, as a two-letter code                                        | `NL`                               |
| `O`                      | Your full legal name, exactly as in the Trade Register               | `Example B.V.`                     |
| `CN`                     | Common name, as agreed with your provider. Maximum 64 characters.    | `Example B.V. eHerkenning signing` |
| `serialNumber`           | Your OIN. Only include it if your provider asks for it in the CSR.   | `00000001123456789000`             |
| `organizationIdentifier` | Required for G4 certificates. Use the value your provider gives you. | Not applicable                      |

Remove any line that your provider doesn't want in the CSR. Your provider issues the certificate with the organization details that it has verified itself, so always check the issued certificate (step 6).

## Step 4: Create and check the CSR

```bash
openssl req -new -key dv-signing.key -config csr.cnf -out dv-signing.csr
openssl req -in dv-signing.csr -noout -verify -subject -nameopt RFC2253
openssl req -in dv-signing.csr -noout -text
```

Check that the output shows:

* `Certificate request self-signature verify OK`
* a subject with your details
* `Public-Key: (3072 bit)`

If the check fails, create the CSR again.

## Step 5: Order the certificate

1. Copy **only** `dv-signing.csr` to a USB stick or other removable storage. Leave the key file and passphrase on the offline computer.
2. Submit the CSR in your provider's portal.
3. Your provider issues the certificate, for example `dv-signing.crt`. If you receive another file format, convert it to PEM following your provider's instructions.

## Step 6: Check the issued certificate

### 6.1 Check that the certificate belongs to your key

Run these three commands. They calculate a fingerprint of the public key in the key file, the CSR and the certificate:

```bash
openssl pkey -in dv-signing.key -pubout -outform DER | openssl dgst -sha256
openssl req  -in dv-signing.csr -pubkey -noout | openssl pkey -pubin -outform DER | openssl dgst -sha256
openssl x509 -in dv-signing.crt -pubkey -noout | openssl pkey -pubin -outform DER | openssl dgst -sha256
```

All three values must be identical. If the last one is different, the certificate doesn't belong to your key. Don't use it.

### 6.2 Check the certificate details

```bash
openssl x509 -in dv-signing.crt -noout -subject -issuer -serial -dates -nameopt RFC2253
openssl x509 -in dv-signing.crt -noout -ext keyUsage,extendedKeyUsage,certificatePolicies,crlDistributionPoints
openssl x509 -in dv-signing.crt -noout -fingerprint -sha256
```

Check that:

* **Organization:** the name is your legal name, and `serialNumber` (or `organizationIdentifier` for G4) shows your OIN or the number your provider assigned. If your provider derived the number from your Chamber of Commerce number, mention this in your ticket.
* **Purpose:** a signing certificate allows _Digital Signature_, an encryption certificate allows _Key Encipherment_, and a TLS client certificate allows _TLS Web Client Authentication_.
* **Validity:** the start date is in the past and the end date is far enough in the future. G1 and G3 certificates can't be relied on after November 2028.
* **Policy:** the certificate policy matches the product you ordered.
* **Fingerprint:** write down the SHA-256 fingerprint. You need it for your ticket.

### 6.3 Check the chain to the PKIoverheid root

On a computer that is connected to the internet, download the root and intermediate certificates for your hierarchy from [cert.pkioverheid.nl](https://cert.pkioverheid.nl/). Check their fingerprints against that website. Put the intermediate certificates together in `intermediates.pem`. Then run:

```bash
openssl verify -show_chain -no-CApath -no-CAstore -CAfile pkioverheid-root.pem -untrusted intermediates.pem dv-signing.crt
```

The result should be `dv-signing.crt: OK`, followed by the chain. A chain that ends at a TEST root, or at a root for natural persons, is not accepted.

### 6.4 Check that the certificate hasn't been revoked

Download the revocation list (CRL) from the address shown under _CRL Distribution Points_ in step 6.2, and run:

```bash
openssl crl -in issuing-ca.crl -inform DER -noout -issuer -lastupdate -nextupdate
openssl crl -in issuing-ca.crl -inform DER -out issuing-ca.crl.pem
openssl verify -crl_check -no-CApath -no-CAstore -CAfile pkioverheid-root.pem -untrusted intermediates.pem -CRLfile issuing-ca.crl.pem dv-signing.crt
```

Check that the _next update_ date is in the future and that verification returns `OK`.

Only use the public certificate for these online checks. The private key stays offline.

## Step 7: Send the public certificate to us

Open a ticket in the support portal and include:

* the **public certificate** in PEM format, one file per certificate
* its **SHA-256 fingerprint**, typed in the ticket text, so that we can compare it with the file
* the **purpose** (signing, encryption or TLS client), the **environment** (pre-production or production) and the **service** it belongs to
* any intermediate certificate that is not published at cert.pkioverheid.nl

We check the certificate and reply with the result: accepted, or rejected with the reason. After we have set it up, we tell you in which environment it is active.

Then install the key and certificate in your own systems, following the manual of your software.

{% hint style="danger" %}
**Never send:** the private key (`.key`), the passphrase, a PKCS#12 or PFX file, a key backup, or a screenshot of any of these.

If a private key has been sent to anyone or exposed in any other way, treat it as compromised. Follow [Emergency replacement](renew-and-replace-certificates.md#emergency-replacement-after-a-key-is-exposed).
{% endhint %}

## If something goes wrong

| Situation                           | What it means                                                          | What you do                                                           |
| ----------------------------------- | ---------------------------------------------------------------------- | --------------------------------------------------------------------- |
| Your provider rejects the CSR       | The details or key size don't match the provider's requirements        | Correct `csr.cnf` or the key size and repeat steps 2 to 4             |
| The fingerprints in step 6.1 differ | Wrong key or wrong certificate file                                    | Find the matching pair. Never try to fix this by exporting keys.      |
| The chain check fails               | An intermediate certificate is missing, or the wrong root is used      | Download the correct chain. If it still fails, contact your provider. |
| We reject the certificate           | Wrong organization, wrong purpose, expired, revoked or not PKIoverheid | Order a correct certificate                                           |
| You lost the passphrase             | The key can't be used                                                  | Create a new key and order a new certificate                          |

If your provider uses a different process, for example creating the key in its own portal or in your browser, follow your provider's process. Make sure that the private key stays under your control, and mention the method in your ticket.

Until we have registered your certificate, you can throw away a key and CSR and start again. After registration, follow <a href="renew-and-replace-certificates.md" target="_blank">Renew and replace your certificates</a>.

## Records to keep

Keep the OpenSSL version output, `csr.cnf`, the CSR, the output of the checks in step 6, your provider's order confirmation and your ticket number. Never keep the private key or passphrase in the same place as these records.

## Next steps

* [Enable eHerkenning](enable-eherkenning.md)
* [Renew and replace certificates](renew-and-replace-certificates.md)
