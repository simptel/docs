---
description: >-
  Common symptoms when logins fail, their likely causes and what to do.
---

# Troubleshoot login problems

| Symptom                               | Likely cause                                                                     | What to do                                                                                                          |
| ------------------------------------- | -------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| We reject every request               | Signing certificate not in your metadata, wrong `Destination`, or unknown index  | Compare your settings with the values we sent you                                                                   |
| Your application rejects the result   | Clock difference, wrong ACS address, or outdated broker metadata                 | Check time synchronization and your metadata version                                                                |
| Decryption fails                      | Wrong private key, or the certificate in the catalog isn't the one you installed | Compare fingerprints. See [step 6](../implementation/connect-your-own-saml-application.md#step-6-check-the-result-before-you-log-the-user-in). |
| Wrong level or wrong service          | Wrong `AttributeConsumingServiceIndex`                                           | Correct the index                                                                                                   |
| European login fails immediately      | The eIDAS setting isn't active yet, or the service is a portal                   | Wait for our activation confirmation, or use a non-portal service                                                   |
| An error page is shown at the European Identity Hub | The request doesn't meet the specification                                       | Send us the request ID and time                                                                                     |

Report a suspected security problem, or user data that looks incorrect, **straight away** through your ticket and the urgent contact route. The terms of use require this.

If the problem continues, see [Get support and report incidents](get-support-and-report-incidents.md).

## Next steps

* [Get support and report incidents](get-support-and-report-incidents.md)
* [Service levels](service-levels.md)
