# Machine-to-machine

In the machine-to-machine (M2M) model, a machine, application or service authenticates to another service without a person signing in. The Machine Identity Hub gives each machine its own identity, so that every call between services can be authenticated, authorized and traced.

## How it works

* **Register the machine:** each service, workload or device gets a machine identity in the tenant, with its own credentials.
* **Authenticate:** the machine proves its identity to the Machine Identity Hub with its credentials and receives a short-lived assertion.
* **Call the service:** the machine presents the assertion to the service it calls. The receiving service checks the assertion and the permissions of the machine.

## Good practice

* Give each machine its own identity; never share credentials between services.
* Grant each machine only the permissions it needs.
* Rotate credentials regularly, and revoke them at once when a machine is retired or compromised.
* Use the Audit Hub to review which machines called which services.

## Related

* [Human-to-machine](../README.md)
