# AWS Certified Security - Specialty (SCS-C03) Study Guide and Practice Questions (2026)

Practical open study guide for **AWS Certified Security - Specialty (SCS-C03)**: official exam format, domain weight breakdown, high-yield concepts, and 5 explained practice questions.

> Full interactive study guide and free 20-question timed mock: [PassIT SCS-C03 Study Guide](https://passitstudy.com/en/guides/aws_scs_c03/) ([Español](https://passitstudy.com/guides/aws_scs_c03/) | [Português](https://passitstudy.com/pt-br/guides/aws_scs_c03/))

## Exam format at a glance

- **Exam code:** `SCS-C03`
- **Vendor:** AWS
- **Mock format:** 65 questions in 170 minutes
- **Passing threshold:** 75%
- **Official syllabus:** [AWS official exam guide](https://aws.amazon.com/certification/certified-security-specialty/)

## Official syllabus domains and weights

Focus your first study sessions on **Identity and Access Management** (20% of the exam).

| Domain | Weight |
| :--- | :---: |
| Identity and Access Management | 20% |
| Infrastructure Security | 18% |
| Data Protection | 18% |
| Detection | 16% |
| Incident Response | 14% |
| Security Foundations and Governance | 14% |

## High-yield concepts and exam traps

### Customer Managed Keys (CMK) vs AWS Managed Keys

A CMK is like a customized key you hire a locksmith for and decide who uses it, while the AWS Managed Key is the generic key the bank keeps fixed in the service safety deposit box.

Symmetric and asymmetric keys in KMS are divided into those fully managed by the user (CMK) and those automatically created and managed by AWS services for specific resources.

- Customer Managed Keys (CMK) allow total control over policies, rotation, auditing in CloudTrail, and scheduled deactivation or deletion.
- AWS Managed Keys are automatically created by services like S3 or EBS when using default encryption and do not allow policy modification.
- AWS Owned Keys are multi-account keys fully managed by AWS and hidden from the client for shared services.
- Symmetric keys are used for internal encryption and decryption; asymmetric keys (RSA/ECC) are used for digital signatures or end-to-end encryption outside of AWS.

### AWS Incident Response Playbooks

Incident response in AWS requires rapid and automated orchestration to mitigate threats without losing critical forensic evidence.

- Amazon EventBridge detects security alerts from GuardDuty, Macie, or Config and triggers automated response flows.
- AWS Systems Manager Automation executes predefined runbooks (such as AWS-GetResponse) to isolate resources.
- AWS Lambda can integrate with EventBridge for customized remediation actions at scale.
- Centralized logs in S3 and CloudTrail allow you to securely reconstruct the attack timeline.

### Amazon GuardDuty Core Mechanics

GuardDuty is like a smart home alarm system that analyzes who enters, through where, and what they do, alerting you if it detects strange behavior without needing to install cameras in every room.

Amazon GuardDuty is a managed threat detection service that continuously monitors AWS logs to identify malicious or unauthorized behavior.

- Analyzes key data sources: VPC Flow Logs, CloudTrail Management and S3 Data Events, DNS Logs, and EKS Audit Logs.
- Uses AWS-native threat intelligence, Machine Learning, and heuristic anomaly analysis.
- Operates at the account level and can be configured as a delegated administrator for the entire AWS Organization.
- Emits structured findings that can be exported to EventBridge and Security Hub.

### AWS Organizations & Account Governance

It's like an office building where the general manager (Management Account) sets the general security rules that apply to all departments (OUs).

AWS Organizations allows centralized management of multiple AWS accounts under a single hierarchical structure based on Organizational Units (OUs). The Management account (formerly Master) centralizes billing and governance, while member accounts host isolated workloads.

- Management Account: Financial control and centralized account creation, never for production workloads.
- Organizational Units (OUs): Logical grouping of accounts to apply homogeneous security policies and controls.
- Service Control Policies (SCPs): Maximum permission limits that restrict what users and roles can do in member accounts.
- Tag Policies: Ensure compliance with tagging standards across the organization's account hierarchy.

### IAM Policies Evaluation Logic

It is like a building with multiple guards at the door: if even a single guard explicitly denies you entry (Deny), you cannot enter, even if everyone else lets you pass (Allow).

The IAM engine evaluates all applicable policies for a request, determining the final outcome through a strict algorithm that prioritizes explicit denials over any other permission.

- **By default**: Everything is denied (Implicit Deny)
- **An Explicit Deny exists at any level**: Overrides any permission and wins immediately
- **Permission granted ("Allow")**: Granted only if it does not conflict with any prior Deny in the hierarchy

## Sample practice questions (with explanations)

### Question 1

A company has 60 AWS accounts in an organization in AWS Organizations and creates about five new accounts each month. Amazon GuardDuty is enabled only in the management account today. The security team must enable GuardDuty in every existing and future account in all active Regions, and must review all findings from a dedicated security tooling account. The management account must not be used for daily security operations.

Which solution will meet these requirements?

- **A.** From the management account, designate the security tooling account as the GuardDuty delegated administrator in each Region. Set auto-enable to all accounts there.
- **B.** From the management account, designate the security tooling account as the GuardDuty delegated administrator in each Region. In that account, set auto-enable to new accounts only.
- **C.** Keep the management account as the GuardDuty administrator account. Set auto-enable to all accounts in the organization, and give the security team a role in the management account.
- **D.** From the management account, designate the security tooling account as the GuardDuty delegated administrator in the home Region only. In that account, set auto-enable to all accounts.

<details>
<summary>Show answer and explanation</summary>

**Correct answer: A**

To manage Amazon GuardDuty across an entire AWS Organization, you must designate a delegated administrator account and enable auto-enable for all existing and future member accounts so coverage applies automatically. Designating this from the management account ensures centralized visibility in the security tooling account without performing security operations in the root account. Option B only covers new accounts, Option C incorrectly keeps the management account active for operations, and Option D restricts delegation to a single Region.

</details>

### Question 2

A security team has packaged 14 AWS Config rules and their remediation actions to collect PCI DSS evidence. AWS Config is recording in all 70 accounts of the company's organization, and the team administers AWS Config from a delegated administrator account. Every account, including accounts that join later, must be evaluated against the same rules with the same remediation, and member account administrators must not be able to delete the rules.

Which solution will meet these requirements?

- **A.** Deploy the rules and remediation actions as an organization conformance pack from the delegated administrator account.
- **B.** Deploy the rules and remediation actions as a conformance pack in each member account by using an AWS CloudFormation StackSet with automatic deployment.
- **C.** Deploy the rules as organization AWS Config rules from the delegated administrator account. Configure the remediation actions in each member account after it joins.
- **D.** Create an AWS Config aggregator in the delegated administrator account. Add the 14 rules to the aggregator, and let the aggregator evaluate every source account.

<details>
<summary>Show answer and explanation</summary>

**Correct answer: A**

AWS Config organization conformance packs allow security teams to deploy a set of rules and remediation actions across all existing and future accounts within an AWS Organization from a delegated administrator account. This ensures uniform compliance evaluation and prevents member account administrators from tampering with or deleting the rules. StackSets or individual account deployments are harder to manage and do not automatically lock down rules against member tampering.

</details>

### Question 3

Amazon GuardDuty reports an UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration.OutsideAWS finding in a production account. The finding names an IAM role that is attached to an Amazon EC2 instance in an Auto Scaling group behind an Application Load Balancer. The instance still allows IMDSv1, and a server-side request forgery (SSRF) flaw was reported last week in the web application that runs on the instance.

What is the MOST likely explanation for this finding?

- **A.** An attacker obtained the role's temporary credentials from the instance metadata service. The attacker is using them from an IP address outside AWS.
- **B.** An attacker obtained the role's temporary credentials from the instance metadata service. The attacker is using them from an EC2 instance in another AWS account.
- **C.** The instance is sending traffic to an IP address outside AWS that appears on a GuardDuty threat list. The address belongs to a command and control server.
- **D.** An IAM user's long-term access key that is stored on the instance is being used. The calls come from an IP address outside AWS that the account has not used before.

<details>
<summary>Show answer and explanation</summary>

**Correct answer: A**

The GuardDuty finding UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration.OutsideAWS indicates that temporary security credentials associated with an instance profile were used from an external IP address outside of AWS. Given the presence of an SSRF vulnerability and IMDSv1 enablement, an attacker likely queried the instance metadata service to steal the IAM role's temporary credentials and exfiltrated them for external use. This finding specifically relates to metadata credential theft rather than cross-account EC2 usage or long-term static keys.

</details>

### Question 4

A company has an AWS CloudTrail trail that logs management events for its account. The company must also log every object-level read and write in one Amazon S3 bucket that stores payroll files. The account has 400 other buckets with heavy traffic, so CloudTrail charges must not include data events for any other bucket, including buckets that teams create later.

Which solution will meet this requirement?

- **A.** Add an advanced event selector for S3 data events to the trail. Set a resources.ARN condition that starts with the payroll bucket's ARN followed by a slash.
- **B.** Add an advanced event selector for S3 data events to the trail. Set resources.type to AWS::S3::Object with no condition on resources.ARN.
- **C.** Add an advanced event selector for S3 data events to the trail. Set a resources.ARN condition that equals the payroll bucket's ARN with no slash.
- **D.** Turn on S3 server access logging for the payroll bucket only. Deliver the access logs to the trail's bucket, and let CloudTrail process them as data events.

<details>
<summary>Show answer and explanation</summary>

**Correct answer: A**

An advanced event selector with a resources.ARN condition starting with the payroll bucket's ARN followed by a slash (prefix match) precisely scopes data event logging to only that bucket and its objects. Any new objects added under that bucket will also be covered. Option B is incorrect because setting resources.type to AWS::S3::Object without an ARN condition would attempt to enable data events for all S3 objects across all buckets, causing excessive charges. Option C is incorrect because an exact ARN match (no slash) would fail to cover objects that are logical children of the bucket prefix. Option D is incorrect because server access logs are a separate feature and do not function as CloudTrail data events.

</details>

### Question 5

A company's security team must investigate which Amazon EC2 instances in a VPC communicate with suspicious external IP addresses. The VPC has no flow logs yet. Analysts need to run SQL queries over 12 months of traffic records from the VPC, and most queries filter on a single day.

Which solution will meet these requirements MOST cost-effectively?

- **A.** Create a VPC flow log that publishes to Amazon S3 in Apache Parquet format with hourly partitions. Query the flow logs by using Amazon Athena.
- **B.** Create a VPC flow log that publishes to Amazon S3 in plain text format with the default fields. Query the flow logs by using Amazon Athena.
- **C.** Create a VPC flow log that publishes to Amazon CloudWatch Logs with a 12-month retention period. Query the flow logs by using CloudWatch Logs Insights.
- **D.** Enable Amazon GuardDuty for the account. Query the VPC flow log records that GuardDuty analyzes by using Amazon Athena.

<details>
<summary>Show answer and explanation</summary>

**Correct answer: A**

VPC flow logs published to Amazon S3 in Apache Parquet format with hourly partitions are the most cost-effective storage method for long-term traffic analysis. Amazon Athena can query this data using standard SQL, and filtering by a single day leverages partition pruning to minimize costs. Option B is incorrect because plain text format compresses less efficiently than Parquet, increasing storage costs. Option C is incorrect because CloudWatch Logs Insights charges per query and has storage limits that make 12 months of full VPC traffic expensive. Option D is incorrect because GuardDuty analysis is not a query interface for analysts and does not provide a self-service SQL interface over raw flow logs.

</details>

## Continue practicing

- **Full online study guide & flashcards:** [SCS-C03 Study Guide on PassIT](https://passitstudy.com/en/guides/aws_scs_c03/)
- **5 more explained exam questions:** [SCS-C03 Free Exam Questions](https://passitstudy.com/en/certifications/aws_scs_c03/practice/)
- **Free 20-question timed mock (no sign-up):** [Start free SCS-C03 mock exam](https://passitstudy.com/en/demo/aws_scs_c03/#demo)
- **Complete bank (1,894 explained questions, 120 flashcards, 55 cheat-sheet cards, 6 guide chapters, €2.99 one-time, no subscription):** [SCS-C03 Certification Pack](https://passitstudy.com/en/certifications/aws_scs_c03/)

## Disclaimer

Independent exam preparation notes written from public AWS exam objectives. Not affiliated with or endorsed by AWS. Contains original practice questions, never leaked dumps.
