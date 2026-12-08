---
description: >-
  How to test your connection in pre-production, request production and check
  your service after go-live.
---

# Test your connection and go live

{% hint style="info" %}
**Who is this for?** Developers, testers and the service owner. This applies to every implementation: your own SAML application, Keycloak or TF Platform.
{% endhint %}

{% hint style="warning" %}
**Always test in pre-production first.** Every change, including a new connection, service, attribute or certificate, is set up and tested in pre-production before it reaches production. We don't skip this step, also not for small or urgent changes.
{% endhint %}

## How we support you

You don't go live alone. We support you from the first test to the first production login:

* We set up your configuration in pre-production and confirm the details of the test network.
* We take part in the tests below and help you solve failed tests.
* We review your test results and tell you what is still missing before production.
* We plan the activation moment with you, set up production and stay available during activation.
* We check the first production logins with you and follow up anything unusual in your ticket.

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

## Dry run of the go-live

Before you go to production, you rehearse the go-live in pre-production. A dry run uses the same runbook, the same people and the same timing as the real go-live, so that the production go-live holds no surprises.

### Write your go-live runbook

List every step of your go-live in order. For each step, note:

* what happens and who does it, at your side and at ours;
* how long it takes;
* how you check that it worked;
* how you undo it if it fails.

Keep the runbook for production identical to the one for pre-production. Only the environment values differ: metadata, certificates, endpoints and the console address.

### Run the dry run

1. **Plan the dry run** with us in your ticket: date, time window and the contact persons of both teams.
2. **Deploy your configuration** in pre-production the same way you will deploy it in production, from the same release.
3. **Run the smoke tests** within the window: tests 1, 4 and 7 above and, if enabled, test 15.
4. **Roll back:** switch off your login button and ask us to restore the previous settings. Check that your users would see the previous situation.
5. **Switch on again** and repeat the smoke tests.
6. **Record the result** in your ticket: the time each step took, issues found and changes to your runbook.

The dry run passes when every step finished within the planned window, the smoke tests passed, the rollback worked and no issues are open. If it doesn't pass, fix the issues, update your runbook and repeat the dry run.

## Go live

1. **Request production** in a new ticket. Include your production metadata and certificates (never pre-production keys), your go-live runbook and the result of the dry run, confirm that all tests have passed and give your written approval for production.
2. **Go or no-go.** We approve production when your onboarding file is complete, every test has passed (or has an agreed limitation), the dry run has passed, and your production metadata and certificates are valid. A passed pre-production test doesn't automatically mean approval.
3. **Plan the activation window** with us: a working day on which both teams are available, outside your busy hours. Your service must be in the production network catalog at least **2 hours** before the window starts.
4. **Activate.** We set up production and confirm in your ticket. You follow your runbook and run the smoke tests in production. We stay available during the window.
5. **Roll back if needed.** If a smoke test fails and you can't fix it within the window, switch off your login button and tell us in your ticket. We restore the previous settings. Plan a new window after the cause is fixed and tested in pre-production.

### Check after go-live

1. Log in once with a real user who has an authorization. Check the organization, service and level of assurance in your audit log.
2. Check that a user without an authorization is refused.
3. Check that logout works.
4. Keep an eye on your error rate during the first working day and report anything unusual in your ticket.

## Switch login off

* **Your side first:** switch off the eHerkenning or European login button in your application. This takes effect immediately.
* **Our side:** on your ticket, we restore the previous connection settings or switch off the connection.
* **Don't use the service catalog as an on/off switch.** Withdrawing an entry goes through the publication stages and doesn't take effect immediately.

To stop offering European login permanently, first remove the button, then ask us to remove the eIDAS settings. Your ServiceID, ServiceUUID and eHerkenning authorizations are not affected.

## Records to keep

Keep your test results, your metadata versions and your certificate fingerprints. The trust framework requires us to keep positive test results for your connection and show them to the supervisor on request, so your test results become part of your onboarding file.

## Next steps

* [Monitor your logins, services and certificates](../console/monitor-your-logins-services-and-certificates.md)
* [Renew and replace certificates](../configure/renew-and-replace-certificates.md)
* [Enable European login](../configure/enable-european-login.md)
* [Request additional attributes](../configure/request-additional-attributes.md)
