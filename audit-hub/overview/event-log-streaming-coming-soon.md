# Event log streaming

Stream the audit log of TF Platform to your own SIEM system, so that your security team can monitor, alert on and retain platform activity together with your other logs.

#### Steps to configure audit log streaming <a href="#workflow" id="workflow"></a>

1. Prepare destination and retrieve required credentials. This step varies slightly depending on your SIEM system.
2. Configure the audit log streaming destination in the portal.&#x20;
3. Verify the connection. Use the connection test in the TF Platform UI to generate a log and send it to your SIEM system. Alternatively, take any action in the platform that produces an audit log, such as attempting to log in to TF Platform.
4. View the audit log on your external SIEM system to confirm that streaming is properly configured.
