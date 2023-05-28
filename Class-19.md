## What are some of the IoCs that GuardDuty can detect?

GuardDuty is a threat detection service provided by Amazon Web Services (AWS) that uses intelligent algorithms and machine learning to analyze various data sources and detect potential security threats in your AWS environment. It leverages a wide range of indicators of compromise (IoCs) and data sources to identify malicious activity. Here are some examples:

Indicators of Compromise (IoCs) Detected by GuardDuty:

Unauthorized access and usage of AWS credentials
Communication with known command-and-control (C2) servers
Anomalous API calls or patterns
Unusual network traffic patterns, such as port scanning or attempts to exploit vulnerabilities
Inbound or outbound traffic to suspicious IP addresses or blacklisted domains
DNS requests to known malicious domains
Activity from compromised instances or accounts
Unusual data exfiltration or large data transfers

## What are some of the data sources which GuardDuty can use?

Data Sources Used by GuardDuty:

AWS CloudTrail logs: GuardDuty analyzes CloudTrail logs to detect unauthorized API activity and unusual API calls.
Amazon VPC Flow Logs: GuardDuty monitors network traffic within your Virtual Private Cloud (VPC) to identify suspicious communication patterns and traffic anomalies.
DNS logs: DNS request logs are analyzed to identify connections to known malicious domains or suspicious DNS behavior.
AWS CloudWatch Events: GuardDuty analyzes CloudWatch Events to detect activities related to AWS resources and configurations that may indicate a security issue.
AWS CloudFormation logs: GuardDuty examines CloudFormation logs to detect changes in resource configurations that might be indicative of a security incident.

## How does GuardDuty use access behavior to spot potential malicious activity?

Using Access Behavior to Spot Malicious Activity:

GuardDuty analyzes access behavior to identify potential malicious activity by comparing the observed behavior against established baselines and known patterns. It looks for deviations and anomalies that might indicate a security threat. Some access behavior patterns that GuardDuty considers include:

Anomalous API calls: GuardDuty tracks API calls and flags unusual patterns or spikes in activity that deviate from normal usage.
Unauthorized access attempts: GuardDuty detects and alerts on failed login attempts, especially those originating from suspicious IP addresses or unusual geographic locations.
Privilege escalation: GuardDuty monitors changes to user privileges and permissions, looking for unauthorized escalation attempts.
Data exfiltration: GuardDuty analyzes network traffic and data transfers to identify large or unusual data transfers that may indicate data exfiltration attempts.
Compromised instances or accounts: GuardDuty detects instances or accounts that are exhibiting behavior inconsistent with their normal usage, which could indicate a compromise.
By combining these access behavior analysis techniques with the extensive list of IoCs and data sources, GuardDuty helps identify potential security threats in your AWS environment and provides alerts for further investigation and response.

### Source

[What is Amazon GuardDuty?](https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html)

[AWS re:Inforce 2019: Threat Detection on AWS: An Introduction to Amazon GuardDuty (FND216)](https://www.youtube.com/watch?v=czsuZXQvD8E&ab_channel=AmazonWebServices)