# Connect your application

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

* Your onboarding is _approved for pre-production_. See <a href="../1.-getting-started/onboard-as-a-service-provider.md" target="_blank">Onboard as a service provider</a>.
* We have accepted your **signing**, **encryption** and **TLS client** certificates for the environment. See <a href="../4.-certificates/request-a-pkioverheid-certificate.md" target="_blank">Request a PKIoverheid certificate</a>.
* Your service is set up and you have received its **ServiceID** and **index**. See <a href="publish-and-manage-services.md" target="_blank">Publish and manage your services</a>.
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
| **Technical contact and test dates** | A shared mailbox, a phone number and your planned test window                               | `beheer@example.nl`                                  |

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
| **Represented organization**  | The represented organization (for example its KvK number) and any branch restriction are present and allowed by your service.                       |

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

## Add European login (eIDAS)

European login lets users from other EU and EEA countries log in to your service with a login means from their own country. It runs through the same connection, through the Dutch eIDAS connection, which the trust framework calls the _eIDAS Berichtenservice_.

### Check whether European login applies to you

| Question                             | Rule                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| ------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Must you offer it?**               | Organizations with a public task are generally required to accept European login means. According to [eherkenning.nl](https://www.eherkenning.nl/en/service-providers/clients-in-europe-eidas), this applies when Dutch users can log in to your service with DigiD Substantial or eHerkenning EH3 or EH4, and the same page states that services at a lower level must also offer it. Ask your legal adviser to confirm your position. |
| **Can your service be enabled?**     | The service must have the settings **eIDAS inbound** and **public domain**. Public domain is only available to administrative bodies under Article 1:1 of the General Administrative Law Act (_Awb_).                                                                                                                                                                                                                                   |
| **Do you need a second connection?** | No. European login uses the same connection as eHerkenning.                                                                                                                                                                                                                                                                                                                                                                             |

{% hint style="info" %}
**Currently available for organizations.** Through the eID Hub, European login is currently available for users who log in **on behalf of an organization** (legal persons). If you also need to serve individuals (natural persons), tell us in your request so that we can discuss the options with you.
{% endhint %}

### What changes for your service

1. **Your service keeps its identifiers.** We add the eIDAS settings to your existing catalog entry. Your ServiceID, ServiceUUID and existing eHerkenning authorizations stay the same.
2. **You show a separate button.** Your login page must have a separate button for European login, next to your eHerkenning button.
3. **No country list on your website.** Only the eIDAS connection shows the country selection. You must not show your own.
4. **No remembered choice.** The choice of European login is not stored for next time.
5. **No portal services.** European login doesn't work for portal services.
6. **Websites only.** European login works for web services, not for native apps.

### The European login button

* Show the button **separately** from your eHerkenning button.
* Place the **EU flag next to** the button. The flag itself must not be the button.
* The button starts a login in which the eIDAS connection is preselected. We send you the identifier to use for this in your ticket.
* Use the logos, standard texts and key messages from the official **eIDAS communication toolkit** in all communication about European login.

### Level of assurance

The level registered for your service determines the level the European login means must have:

| Your service's level | Required eIDAS level |
| -------------------- | -------------------- |
| EH2 and EH2+         | Low                  |
| EH3                  | Substantial          |
| EH4                  | High                 |

You can't set a different level for European users on the same service. A different level requires a new service.

### What you receive

For a user who logs in on behalf of an organization from another country, you receive:

* the identifier of the represented organization: `urn:etoegang:1.11:EntityConcernedID:eIDASLegalIdentifier`
* **two linked assertions**: one for the login and one for the authorization to represent the organization

Your application must process both assertions. The identifier is encrypted for your encryption certificate. To receive extra data, such as the organization name, see <a href="../2.-logging-in/request-additional-attributes.md" target="_blank">Request additional attributes</a>.

### Request European login

1. **Decide whether European login applies to you**, and record the legal basis on which you are an administrative body.
2. **Prepare your application** to process two assertions, link identifiers to accounts, and continue when an optional attribute is missing.
3. **Add the European login button** to your pre-production login page.
4. **Open a ticket** with the subject _Enable European login (eIDAS): \<ServiceID>_ and include:

| Information                                                       | Example                                                                                                                    |
| ----------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| Organization and OIN                                              | Voorbeeld Gemeente, `00000001123456789000`                                                                                 |
| ServiceID                                                         | `urn:etoegang:DV:00000001123456789000:services:1`                                                                          |
| Legal basis for public domain                                     | "Municipality; administrative body under Article 1:1 Awb"                                                                  |
| User types                                                        | Organizations (legal persons)                                                                                              |
| Accepted identifiers, in order of preference                      | `eIDASLegalIdentifier`                                                                                                     |
| Additional attributes                                             | None, or see <a href="../2.-logging-in/request-additional-attributes.md" target="_blank">Request additional attributes</a> |
| Pre-production login page address, so that we can view the button | `https://acc.service.example.nl/login`                                                                                     |
| Screenshot of the login page                                      | Attached                                                                                                                   |
| Planned production date                                           | March 1, 2027                                                                                                              |

5. **We review your request**, set it up in pre-production and confirm the details for the test network.
6. **Run the tests** below, then **approve production** in writing.
7. **We set up production.** After the publication stages, check that your ServiceID shows the eIDAS settings in the network catalog. Then publish the button and your user communication.

{% hint style="warning" %}
Don't show the European login button in production before we confirm activation. Without the eIDAS setting, the login fails.
{% endhint %}

Tell users which services accept European login, which level is required, and which alternative channel they can use if their country or login means isn't available.

### What is outside our control

Which countries and login means are available, the screens shown by the eIDAS connection and by the user's own country, the data a country sends, and the availability of foreign systems are not controlled by Simptel or by you. We pass on the result without changes.

## Test in pre-production

We take part in these tests. Record each result with the date and time, environment, application version, request ID and outcome (pass or fail). Add a screenshot or log line **without personal data**. A test that you didn't run doesn't count as passed.

### eHerkenning

| #  | Test                                                                  | Expected result                                      |
| -- | --------------------------------------------------------------------- | ---------------------------------------------------- |
| 1  | Login by a user with an authorization for the service                 | Logged in, with the correct organization and service |
| 2  | Login at the required level and at a higher level                     | Accepted                                             |
| 3  | Login with an authorization limited to one branch (if you allow this) | Restriction received and applied                     |
| 4  | Logout                                                                | Your session ends and we accept the logout request   |
| 5  | Two of your encryption certificates active at the same time           | Login and decryption work                            |
| 6  | User cancels                                                          | Not logged in, with a clear message                  |
| 7  | User without an authorization for the service                         | Not logged in                                        |
| 8  | Request signed with a certificate that isn't in your metadata         | Rejected by us                                       |
| 9  | Request with an unknown service index or unregistered ACS address     | Rejected by us                                       |
| 10 | Result with a changed signature (simulated in your test setup)        | Rejected by your application                         |
| 11 | Same result sent a second time                                        | Rejected by your application                         |
| 12 | Expired result, or wrong `InResponseTo`, audience or recipient        | Rejected by your application                         |
| 13 | Artifact resolution without your client certificate                   | Refused                                              |
| 14 | Logged-in user without permission in your application                 | Access denied by your application                    |

### European login (if enabled)

| #  | Test                                                         | Expected result                                                                                             |
| -- | ------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------- |
| 15 | Login on behalf of an organization at the registered level   | Logged in. Two linked assertions, the identifier decrypts, and the session is for the correct organization. |
| 16 | Login with a means below the required level                  | Not logged in                                                                                               |
| 17 | User cancels at the eIDAS connection or in their own country | `AuthnFailed`, not logged in                                                                                |
| 18 | Optional attribute not delivered                             | Logged in, attribute missing, application continues                                                         |
| 19 | Required attribute not delivered                             | Not logged in, clear message                                                                                |
| 20 | Login page                                                   | Separate button, EU flag next to it, no country list on your page                                           |
| 21 | Expired or repeated result                                   | Rejected by your application                                                                                |

Never send decrypted identifiers, private keys or complete assertions in your ticket.

## Go live

1. **Request production** in a new ticket. Include your production metadata and certificates (never pre-production keys) and confirm that all tests have passed.
2. We approve production when your onboarding file is complete, every test has passed (or has an agreed limitation), and your production metadata and certificates are valid. A passed pre-production test doesn't automatically mean approval.
3. We set up production and tell you the activation time in your ticket.

### Check after go-live

1. Log in once with a real user who has an authorization. Check the organization, service and level of assurance in your audit log.
2. Check that a user without an authorization is refused.
3. Check that logout works.
4. Keep an eye on your error rate during the first working day and report anything unusual in your ticket.

## Troubleshooting

| Symptom                               | Likely cause                                                                     | What to do                                                                                                          |
| ------------------------------------- | -------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| We reject every request               | Signing certificate not in your metadata, wrong `Destination`, or unknown index  | Compare your settings with the values we sent you                                                                   |
| Your application rejects the result   | Clock difference, wrong ACS address, or outdated broker metadata                 | Check time synchronization and your metadata version                                                                |
| Decryption fails                      | Wrong private key, or the certificate in the catalog isn't the one you installed | Compare fingerprints. See [step 6](connect-your-application.md#step-6-check-the-result-before-you-log-the-user-in). |
| Wrong level or wrong service          | Wrong `AttributeConsumingServiceIndex`                                           | Correct the index                                                                                                   |
| European login fails immediately      | The eIDAS setting isn't active yet, or the service is a portal                   | Wait for our activation confirmation, or use a non-portal service                                                   |
| An error page is shown at the eID Hub | The request doesn't meet the specification                                       | Send us the request ID and time                                                                                     |

Report a suspected security problem, or user data that looks incorrect, **straight away** through your ticket and the urgent contact route. The terms of use require this.

## Switching login off

* **Your side first:** switch off the eHerkenning or European login button in your application. This takes effect immediately.
* **Our side:** on your ticket, we restore the previous connection settings or switch off the connection.
* **Don't use the service catalog as an on/off switch.** Withdrawing an entry goes through the publication stages and doesn't take effect immediately.

To stop offering European login permanently, first remove the button, then ask us to remove the eIDAS settings. Your ServiceID, ServiceUUID and eHerkenning authorizations are not affected.

## Records to keep

Keep your test results, your metadata versions and your certificate fingerprints. The trust framework requires us to keep positive test results for your connection and show them to the supervisor on request, so your test results become part of your onboarding file.
