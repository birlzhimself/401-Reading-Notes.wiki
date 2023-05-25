## What were the three commands used for the attack?

The three commands used for the attack were:

Get Credentials - This command obtained security credentials (****-WAF-Role account) for an elevated role access to AWS Web Application Firewall (WAF).
List Buckets - This command used the obtained security credentials to list files and folders (S3 buckets).
Download Files - This command used the obtained security credentials to download files accessible by the credentials.

## What misconfiguration of AWS components allowed the attacker to access sensitive data?

The misconfiguration of AWS components that allowed the attacker to access sensitive data was a misconfigured AWS Web Application Firewall (WAF) that enabled accessing the corresponding AWS EC2 instance/ECS task metadata using Server-side Request Forgery (SSRF). The attacker exploited this misconfiguration to gain access to temporary credentials and access S3 buckets.

## What are two of the AWS Governance practices that could have prevented such attack?

Two AWS Governance practices that could have prevented such an attack are:

Reviewing access paths and permissions: Organizations should review all access paths and permissions from human and non-human identities to data storages, such as S3 buckets. Using Cloud Infrastructure Entitlement Management (CIEM) solutions can automate the detection of over-privileged identities and over-exposed data.

Ensuring least privileged IAM controls: Organizations should enforce least privileged IAM controls by scoping the permissions of each IAM role to enable access only to the necessary AWS resources. Each application, EC2 instance, or autoscaling group should have its own IAM role, and roles should not be shared across unrelated applications.