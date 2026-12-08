# Connect your own SAML application

This guide explains how to connect your application to the eID Hub, so that users can log in to your service with **eHerkenning**, and, if your service qualifies, with **European login (eIDAS)**.

{% hint style="info" %}
**Who is this for?** Developers and technical administrators who build and run the login of your application.
{% endhint %}

Both login options use the **same connection**. You build it once for eHerkenning. European login is an extra setting on the same service, plus a separate button on your login page.

{% hint style="warning" %}
**European login is not "EU Login".** In this guide, _European login_ means that a user from another EU or EEA country logs in with a login means from their own country, through the Dutch eIDAS connection. It is **not** the European Commission's own account service called _EU Login_, which the eID Hub doesn't support. If a colleague or tender asks you to "enable EU Login", check which one they mean.
{% endhint %}

## How the login works

1. The user chooses to log in on your website.
2. Your application sends a signed login request to the eID Hub.
3. The user chooses their eHerkenning provider, or, for European login, their country, and logs in.
4. The eID Hub sends the login result back to your application.
5. Your application checks the result and logs the user in.

The connection uses **SAML 2.0** with the **artifact binding**: instead of sending messages through the user's browser, your application and the eID Hub send each other a short reference (an _artifact_) and fetch the actual message directly over a secure server-to-server connection.

## Before you begin

Make sure that:

* Your onboarding is _approved for pre-production_. See <a href="../get-started/onboard-as-a-service-provider.md" target="_blank">Onboard as a service provider</a>.
* We have accepted your **signing**, **encryption** and **TLS client** certificates for the environment. See <a href="../configure/request-a-pkioverheid-certificate.md" target="_blank">Request a PKIoverheid certificate</a>.
* Your service is set up and you have received its **ServiceID** and **index**. See <a href="../configure/publish-and-manage-services.md" target="_blank">Publish and manage your services</a>.
* Your SAML software supports the HTTP-Artifact binding, SOAP artifact resolution over mutual TLS, RSA-SHA256 signatures and XML decryption.
* Your server clocks are synchronized with a reliable time source.

## Three settings with similar names

| Setting                            | What it is                                                                                                         | Effect of a wrong value                                                                     |
| ---------------------------------- | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------- |
| **AssertionConsumerService (ACS)** | The web address in your application that receives the login result                                                 | The result goes to the wrong address                                                        |
| **AttributeConsumingService**      | A part of your metadata that points to exactly one service (by its ServiceID) and lists the attributes you request | The user logs in to the wrong service, with the wrong level of assurance and authorizations |
| **Service catalog entry**          | The public record of your service                                                                                  | Not needed (we manage this for you)                                                                  |

Your login request refers to the first two by their **index** number.

## Step 1: Request your connection

Open a ticket, **one per service and environment**, with:

| Information                          | Rules                                                                                       | Example                                              |
| ------------------------------------ | ------------------------------------------------------------------------------------------- | ---------------------------------------------------- |
| **Organization and OIN**             | As registered during onboarding                                                             | Example B.V., `00000001123456789000`                 |
| **ServiceID**                        | From your service setup                                                                     | `urn:etoegang:DV:00000001123456789000:services:1`    |
| **Environment**                      | Pre-production first. Production only after approval.                                       | Pre-production                                       |
| **Entity ID**                        | The identifier of your application, in the format `urn:etoegang:DV:<OIN>:entities:<number>` | `urn:etoegang:DV:00000001123456789000:entities:9001` |
| **Signed metadata**                  | See step 2                                                                                  | `dv-metadata-preprod.xml`                            |
| **ACS address(es)**                  | HTTPS. If you have several, mark one as the default.                                        | `https://service.example.nl/saml/acs`                |
| **Artifact resolution address**      | HTTPS, SOAP binding                                                                         | `https://service.example.nl/saml/ars`                |
| **Certificate fingerprints**         | The SHA-256 fingerprints of the certificates in your metadata                               | Not applicable                                        |
| **Technical contact and test dates** | A shared mailbox, a phone number and your planned test window                               | `servicedesk@example.nl`                                  |

We check your request and send you, for that environment:

* our **broker metadata** (signed, interface version 1.13)
* our **TLS trust information** (certificate and chain)
* your assigned **index numbers**

We deliver this material through your ticket. It is not a public download.

## Step 2: Create and sign your metadata

Create **one signed metadata file** (EntityDescriptor) per service. It contains only:

* an `SPSSODescriptor` with `AuthnRequestsSigned="true"` and `WantAssertionsSigned="true"`
* at least one **signing** and one **encryption** `KeyDescriptor`, each with a `KeyName` and a valid PKIoverheid certificate
* at least one `ArtifactResolutionService` with the SOAP binding
* one or more `AssertionConsumerService` addresses, with one marked `isDefault` if you have several
* at least one `AttributeConsumingService` that contains exactly one attribute named after your ServiceID, plus any attributes you request

Don't add other elements. We check the file and use it, not a copy we make ourselves, to set up your connection.

## Step 3: Trust our broker

1. **Load our broker metadata** into your SAML software. It contains the certificates we use to sign messages and the addresses your application sends requests to.
2. **Check signatures only with the certificates in our metadata.** Never trust a certificate that is included inside a message. If the metadata contains more than one signing certificate, accept a signature made with any valid one.
3. **Add our TLS certificate and chain** to your application's trust store if needed. Always check the certificate chain and the host name. Never switch off TLS checks.

{% hint style="warning" %}
When we change our signing certificate, we send you new metadata. Load it before the announced date. Otherwise, your application can't check our messages and users can't log in.
{% endhint %}

## Step 4: Send the login request

### 4.1 Create a signed AuthnRequest

| Attribute                        | Value                                                       |
| -------------------------------- | ----------------------------------------------------------- |
| `ID`                             | A unique value. It must stay unique for at least 12 months. |
| `Version`                        | `2.0`                                                       |
| `IssueInstant`                   | The current time                                            |
| `Destination`                    | The `SingleSignOnService` address from our broker metadata  |
| `Issuer`                         | Your Entity ID                                              |
| `AttributeConsumingServiceIndex` | The index of the service the user logs in to                |

Example (signature not shown):

```xml
<saml2p:AuthnRequest xmlns:saml2p="urn:oasis:names:tc:SAML:2.0:protocol"
                     ID="<unique request ID>"
                     Version="2.0"
                     IssueInstant="<timestamp>"
                     Destination="<SingleSignOnService address>"
                     AttributeConsumingServiceIndex="<service index>"
                     ForceAuthn="false">
    <saml2:Issuer xmlns:saml2="urn:oasis:names:tc:SAML:2.0:assertion">urn:etoegang:DV:00000001123456789000:entities:9001</saml2:Issuer>
    <!-- ds:Signature: sign the request with your signing key (RSA-SHA256) -->
</saml2p:AuthnRequest>
```

{% hint style="danger" %}
**Always sign the request** with your registered signing key, using RSA-SHA256. Unsigned requests are rejected.
{% endhint %}

Rules for the request:

* Use `AssertionConsumerServiceIndex`, **or** leave it out to use your default address. Don't combine an index with an address.
* `ForceAuthn="true"` makes the user log in again, even if they have an existing session. If you include `IsPassive`, it must be `false`.
* If you request a level of assurance, use comparison `minimum` and a level that is not higher than the one in your catalog entry.
* Don't include `Extensions`, `Subject`, `NameIDPolicy` or `Conditions`.
* If you use `RelayState`, keep it to a maximum of 80 bytes and protect its integrity yourself.

Store the request in your application until we fetch it.

### 4.2 Create the artifact

Create a SAML artifact that refers to the stored request. The artifact is a Base64-encoded value made up of:

| Part              | Length   | Value                                             |
| ----------------- | -------- | ------------------------------------------------- |
| **TypeCode**      | 2 bytes  | `0x0004`                                          |
| **EndpointIndex** | 2 bytes  | The index of your artifact resolution service     |
| **SourceID**      | 20 bytes | The SHA-1 hash of your Entity ID                  |
| **MessageHandle** | 20 bytes | A random value that identifies the stored request |

### 4.3 Send the user to the eID Hub

Redirect the user's browser to our `SingleSignOnService` address, with the artifact in the `SAMLart` parameter:

```
<SingleSignOnService address>?SAMLart=<artifact>
```

### 4.4 Answer our request for the message

We send an `ArtifactResolve` request to your artifact resolution address. Your application must:

1. find the stored request that matches the artifact
2. return it, signed, in an `ArtifactResponse`
3. delete it. Each artifact can only be used once.

## Step 5: Receive the login result

After the user has logged in, we send an artifact to your ACS address. Your application sends a signed `ArtifactResolve` request to the artifact resolution address in our metadata and receives the result in an `ArtifactResponse`.

Both directions use **SOAP over mutual TLS**:

* Require a client certificate on your own artifact resolution address.
* Present your TLS client certificate when you connect to ours.

## Step 6: Check the result before you log the user in

Apply **every** check below. If any check fails, don't create a session.

| Check                         | Rule                                                                                                                                                |
| ----------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Signature**                 | The `ArtifactResponse` and the assertion have valid signatures made with a certificate from our metadata. Check this before you read anything else. |
| **Issuer**                    | Matches our Entity ID. The issuer is the broker, not the user's eHerkenning provider.                                                               |
| **Status**                    | `Success`. If the user cancels, you receive a Responder status with `AuthnFailed`: tell the user that they are not logged in.                       |
| **Destination and recipient** | Match your registered ACS address.                                                                                                                  |
| **Audience**                  | Contains your Entity ID.                                                                                                                            |
| **Validity period**           | The `NotBefore` and `NotOnOrAfter` times are met, with a small, documented clock tolerance.                                                         |
| **InResponseTo**              | Matches the ID of a request your application sent that is still open, in the same browser session.                                                  |
| **One-time use**              | Accept each artifact, response ID and assertion ID only once. Keep a record of used IDs for at least the validity period.                           |
| **Level of assurance**        | Is at least the level your service requires. Never accept a lower level. If you didn't request a level, the level in your catalog entry applies.    |
| **Service**                   | The ServiceID in the result is the service the user asked for.                                                                                      |
| **Represented organization**  | The represented organization (for example its Chamber of Commerce number) and any branch restriction are present and allowed by your service.                       |

Reject and log messages that fail, without storing the personal data they contain.

### Decrypt the identifiers

Decrypt identifiers with the private key of your encryption certificate. An identifier can be encrypted for more than one of your certificates, and can have more than one value. Your application must handle both.

Link identifiers to an account in your own system. Don't use them as your primary key.

## Step 7: Decide what the user may do

* **Deny by default.** A successful login proves who is acting and for which organization, for one service. It grants nothing else.
* **Decide on the server**, based on the checked result: service, represented organization, restriction and level of assurance. Never base access on values the browser can change.
* **Apply your own application permissions** after login.
* **Store as little as possible.** Don't store identifiers or attributes you don't need, and don't log decrypted identifiers. For your audit trail, keep the time, request ID, service and outcome.
* **Prevent caching.** Send `Cache-Control: no-cache, no-store` and `Pragma: no-cache` on pages that carry login messages.

## Step 8: Offer logout

Always show a logout option. When the user logs out:

1. end the session in your own application
2. redirect the browser to us with a signed `LogoutRequest`

Don't wait for a logout message from us. We don't send one to your application.

## More than one service

Each service has its own `AttributeConsumingService` in your metadata, with its own index. Your application chooses the service with the `AttributeConsumingServiceIndex` in each login request.

1. **Always send the index** of the correct service. Don't rely on a default.
2. **Check the ServiceID in the result.** If it doesn't match the service the user asked for, don't log the user in.
3. **Request only ServiceIDs that belong to your own organization.**

Several indexes may point to the same ServiceID, for example one login variant with attributes and one without. All attributes requested through those indexes must be declared for that service in the catalog.

## Next steps

* [Test your connection and go live](test-and-go-live.md)
* [Enable European login](../configure/enable-european-login.md)
* [Troubleshoot login problems](../support/troubleshoot-login-problems.md)
