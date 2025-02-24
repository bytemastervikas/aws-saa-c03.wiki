# AWS IAM

## IAM: Users & Groups
1. It is a Global Service.
2. Groups only contain users, not other groups.

## IAM: Permissions
1. Users or Groups can be assigned JSON documents called policies. These policies define the permissions of the users.
2. Least Privilege Principle: Don't give more permissions than a user needs.
3. Structure of a policy:
* Version: policy language version, always include "2012-10-17"
* Id: an identifier for the policy (optional)
* Multiple Statements
* A statement consists of - SEPARC
* Sid: an identifier for the statement (optional)
* Effect: whether the statement allows or denies the access (Allow / Deny)
* Principal: account/user/role to which this policy applied to
* Action: list of actions this policy allows or denies
* Resource: list of resources to which the action applied to
* Condition: conditions for when policy is in effect (optional)
* Example: 

`{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": {
                "AWS": "arn:aws:iam::123456789012:root"
            },
            "Action": [
                "s3:GetObject",
                "s3:ListBucket"
            ],
            "Resource": [
                "arn:aws:s3:::example-bucket",
                "arn:aws:s3:::example-bucket/*"
            ],
            "Condition": {
                "IpAddress": {
                    "aws:SourceIp": "192.168.1.1/32"
                }
            }
        }
    ]
}`


## IAM: Roles
1. Some AWS services will need to perform actions on your behalf. To do so we need to assign Roles.

## IAM: Security Tools
1. IAM Credentials Report (account level)
* A report that lists all your account's users and the status of their various credentials.
2. IAM Access Advisor (user level)
* Show the access levels granted to a user and when they were accessed last time.

## AWS Organizations
1. It is a Global service.
2. Allows to manage multiple AWS accounts.
3. The main account is the management account.
4. Other accounts are member accounts.
5. Member accounts can only be part of one organization.
6. Consolidated Billing across all accounts and single payment method
7. Pricing benefits from aggregated usage (eg.volume discount for EC2, S3 etc.)
8. Shared reserved instances.

## Service Control Policies
1. Service control policies (SCPs) offer central control over the maximum available permissions for IAM users and IAM roles in an organization.
2. They do not apply to the management account (the management account has full admin power).
3. Must have an explicit allow from the root user. (By default does not allow anything - like IAM)

## Resource Policies & aws:PrincipalOrgID
1. aws:PrincipalOrgID can be used in any resource policies to restrict access to accounts that are members of an AWS Organization.

`            "Condition": {
                "StringEquals": {
                    "aws:PrincipalOrgID": "o-xxxxxxxxxx"
                }
            }`


## IAM Roles vs Resource Based Policies
1. Resource Based Policies:
* For cross account access
* When resource based policies are assigned, The principal does not have to give up his permissions.
* Example: User in Account A needs to scan a DynamoDB table in Account A and dump it in S3 bucket in Account B.
2. Role based access:
* You give up your original permissions and take the permissions assigned to the role.
* AWS Services Accessing Other AWS Services: Example: An EC2 instance accessing an S3 bucket using an IAM Role attached to the instance.


## IAM Permission Boundaries
1. It is an advanced feature to use a managed policy to set the maximum permissions an IAM entity can get.
2. IAM Permission boundaries are supported for users and roles (not groups).
3. Use cases:
* Delegate responsibilities to non administrators within their permission boundaries.
* Allow developers to self-assign policies and manage their own permissions while making sure they can't escalate their privileges (=make themselves admin).
* Useful to restrict one specific user instead of whole account using Organizations and SCP.

## IAM Policy Evaluation Logic
1. Decision start with Deny => Deny evaluation => Organizational SCP => Resource Based Policies => Identity Based Policies => IAM Permissions Boundaries => Session Policies  (DORIS)

## AWS IAM Identity Center
1. Successor to AWS SSO
2. One login for all your 
* AWS accounts in AWS Organization
* Business cloud applications e.g. Salesforce, Microsoft 365
* SAML2.0 enabled applications
3. Identity providers:
* Built-in identity store in IAM Identity Center
* 3rd party: Active Directory (AD), OneLogin etc.
4.Can provide fine-grained permissions and assignments

## AWS Directory Services
1. AWS Managed Microsoft AD
* Create your own AD in AWS, manage users locally.
* Establish 'trust' connections with your on-premise AD
2. AD Connector
* Users are managed on the on-premises AD
3. Simple AD
* Can not be joined with on-premise AD

## AWS Control Tower
1. Easy way to setup and govern a secure and compliant multi-account AWS environment based on best practices.
2. Benefits:
* Automate ongoing policy management using guardrails.
* Detect policy violations and remediate them.
* Monitor compliance through an interactive dashboard.

## AWS Control Tower - Guardrails
1. Provide ongoing governance for your Control Tower environment.
2. Preventive Guardrail - using SCPs
3. Detective Guardrail - using AWS Config


