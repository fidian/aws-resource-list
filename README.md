AWS Resource List
=================

Ever have the need to list every resource in every region for an account? We've wanted something like this to check for rogue machines after keys were leaked. It's useful to use when decommissioning an account, yet keeping it around for future machines. Finally, it doesn't hurt to be able to audit what you have running.

What does this do? It writes ARNs and other information to the screen. Here's an example with several rows of data removed. You'll notice the `fake_arn` lines, which list resources where the API does not return an ARN.

    $ ./aws-resource-list --parallel=20
    Account ID: 111222333444
    Alias:  cws-dev-tools-uat
    Regions:    global,ap-northeast-1,ap-northeast-2,ap-south-1,ap-southeast-1,ap-southeast-2,ca-central-1,eu-central-1,eu-west-1,eu-west-2,eu-west-3,sa-east-1,us-east-1,us-east-2,us-west-1,us-west-2
    arn:aws:iam::111222333444:server-certificate/example.com
    arn:aws:iam::111222333444:user/fidian
    arn:aws:iam::111222333444:role/rumkin-aws
    arn:aws:s3:::rumkin-backups
    fake_arn:aws:route53::111222333444:hostedZone:/hostedzone/Z1234567890:hostedZoneName/rumkin.com.
    fake_arn:aws:ec2:ap-northeast-1:111222333444:vpc:vpc-12345678
    fake_arn:aws:ec2:ap-northeast-1:111222333444:networkAcl:acl-12345678
    arn:aws:kms:ap-northeast-1:111222333444:alias/rumkin
    arn:aws:rds:ap-northeast-1:111222333444:db:rumkin

The list goes on and on. It makes a few hundred API calls for each region, so running them in parallel is nearly required.


What it lists
-------------

Global (IAM, S3, CloudFront and others are scanned once, as the special `global` region):

* Budgets, CloudFront distributions and origin access identities, Global Accelerator, Lightsail distributions, Route 53 (hosted zones, health checks, traffic policies, query logging, delegation sets), Route 53 Domains, S3 buckets, Shield protections, WAF web ACLs and rule groups for CloudFront.
* IAM users, groups, roles, customer managed policies, instance profiles, OIDC and SAML providers, server certificates.

In every region:

* Compute: EC2 instances, AMIs, EBS volumes and snapshots, Elastic IPs, key pairs, launch templates, Spot and EC2 Fleets, capacity reservations, Dedicated Hosts, reserved instances, Auto Scaling groups and launch configurations, Lambda functions, Batch, Elastic Beanstalk, App Runner, Lightsail, GameLift, WorkSpaces, AppStream.
* Containers: ECS clusters, services and task definitions, EKS clusters and node groups, ECR repositories.
* Networking: VPCs, subnets, route tables, security groups, network ACLs and interfaces, internet, egress-only, NAT, VPN and transit gateways, transit gateway attachments, VPC endpoints and endpoint services, peering, customer gateways, Client VPN, EC2 Instance Connect endpoints, IPAM, prefix lists, flow logs, load balancers (Classic, Application, Network, Gateway) and target groups, Network Firewall, Route 53 Resolver endpoints, Direct Connect.
* Databases and storage: RDS, Aurora, DocumentDB and Neptune instances, clusters, snapshots and proxies, DynamoDB tables, backups and streams, ElastiCache (including serverless and snapshots), MemoryDB, DAX, Redshift and Redshift Serverless, OpenSearch and OpenSearch Serverless, EFS, FSx, Backup vaults and plans, Glacier, Storage Gateway, Snowball.
* Integration and analytics: SQS, SNS topics and subscriptions, EventBridge buses, rules and schedules, Step Functions, Kinesis, Firehose, Managed Service for Apache Flink, MSK, Amazon MQ, MWAA, Glue, Athena, EMR and EMR Serverless, Data Pipeline, AppSync, API Gateway REST, HTTP and WebSocket APIs.
* Security and management: KMS customer managed keys and aliases, ACM certificates, Private CA, Secrets Manager, CloudTrail, CloudWatch alarms, dashboards and log groups, CloudFormation stacks, Config, SSM, Directory Service, CloudHSM, WAF, Service Catalog, Cognito.
* Others: SageMaker domains, endpoints and notebooks, Transfer Family, SES, CodeBuild, CodeCommit, CodeDeploy, CodePipeline, Device Farm, DMS, Migration Hub, IoT, Greengrass, Lex, Pinpoint, Rekognition, Machine Learning, Mechanical Turk, SWF, Cloud Directory, CloudSearch.

Deleted CloudFormation stacks, terminated EMR clusters, deleted Beanstalk environments, unconfirmed SNS subscriptions and resources owned by AWS (public AMIs, AWS managed keys and prefix lists) are left out.


Installation
------------

The `aws-resource-list` file has its libraries built in, so you can download just that file.

    $ curl -fsSLO https://raw.githubusercontent.com/fidian/aws-resource-list/master/aws-resource-list
    $ chmod 755 aws-resource-list

It needs Bash 3.2 or newer, [AWS CLI v2](https://aws.amazon.com/cli/) and [`jq`](https://jqlang.org/). It uses `getent` (Linux) to skip services that are not in a region; without it (macOS), those calls are made and their errors ignored, which is slower.


Permissions
-----------

There are two policies:

* [`iam-policy.json`](iam-policy.json) - read-only. It allows exactly the list, describe and get actions the scan calls (plus `apigateway:GET` and `budgets:ViewBudget`, which are also read-only). Attach it to whatever does the scan: the role you name with `--role` in each target account, or your own user or role when you scan without `--role`. It is about 8 KB, which is too big for one customer managed policy (6,144 characters) but fits as an inline policy on a role (10,240), or it can be split in two. The AWS managed `ReadOnlyAccess` policy also works.
* [`iam-policy-caller.json`](iam-policy-caller.json) - optional, only for the options that change credentials. Attach it to your own user or role, the one that runs the script. `sts:AssumeRole` is needed for `--role`; replace `ROLE_NAME` with the role's name (and `*` with the account IDs, if you like). `sts:GetSessionToken` and `iam:ListMFADevices` (for your own user only) are needed for `--mfa`. Remove the statements you do not use. The target role's trust policy must also allow you to assume it.

Access denied errors are written to stderr as warnings and the scan continues, so a smaller policy gives a partial list.


Usage
-----

* `--help` - Shows you what options are available.
* `--account=NUM --role=ROLE` - Use these two settings together if you want to switch to another role. The account number is mandatory; you can not use an alias. With only `--account`, the current credentials must belong to that account.
* `--mfa` - Prompt for an MFA code for the first MFA device of the current IAM user and create a session with it. When used with a role, the MFA session is used to assume the role. The code is passed to the AWS CLI in a temporary file, not as an argument.
* `--parallel=NUM` - Run this many AWS calls at once. When unset, this is the number of CPU cores. Going higher, perhaps 10 to 20, is faster.
* `--regions=REGION,REGION,...` - Comma separated list of regions to scan. The special `global` region is IAM, S3, CloudFront, Route 53 and the other global services. The default is `global` and every region that is enabled in the account. Regions that are not enabled are skipped with a warning.

Options need an `=`: `--parallel=10` works, `--parallel 10` does not. Unknown options are an error.

Examples:

    # Everything in the account of the current credentials
    $ ./aws-resource-list --parallel=20 > resources.txt

    # Only global resources and one region
    $ ./aws-resource-list --regions=global,us-east-1

    # Another account, through a role
    $ ./aws-resource-list --account=123456789012 --role=auditor --parallel=20

Resources go to stdout and messages go to stderr. The exit status is 1 when an AWS call failed for a reason other than access being denied or the service not being available, so the list is incomplete.


Upgrading from 1.x
------------------

Version 2.0.0 lists many more resources and fixes regions, errors and credentials. Some output and the exit status changed, so check scripts that read it:

* S3 buckets are real ARNs: `arn:aws:s3:::BUCKET` instead of a `fake_arn:...:bucket:BUCKET` line.
* Network ACLs and network interfaces get a type, like the other EC2 lines: `fake_arn:aws:ec2:REGION:ACCOUNT:networkAcl:acl-...` and `...:networkInterface:eni-...` instead of only the ID.
* Errors exit with status 1: bad options, credentials or regions, and any AWS call that failed for a reason other than access being denied or the service not being available (the list is then incomplete). Access denied is a warning on stderr and does not change the exit status.
* Retired services (CodeStar, Mobile Hub, OpsWorks, Elastic Transcoder, CloudHSM Classic, EC2-Classic, Inspector Classic, Lex V1, WAF Classic and others) are no longer scanned.


Building
--------

Edit `src/aws-resource-list`, not the `aws-resource-list` file in the root folder. That file is built from the source with [BPM](https://github.com/bpm-rocks/bpm) 2.1.1 or newer, which builds in the libraries listed in `bpm.ini`. Commit both files.

    $ bpm install
    $ bpm run build

Tests make no AWS calls. `test/run-tests` runs the built file against a fake `aws` command (`test/fake-bin/aws`) with canned responses shaped like the AWS CLI output, and checks every call and line of output. After changing what is scanned, run `test/run-tests --update` and review the changes to `test/expected-calls.txt` and `test/expected-output.txt`. `test/check-cli-arguments` runs those calls through the real AWS CLI with no network to catch unknown commands and options.

CI checks that the built file is up to date (`bpm run check`), runs ShellCheck, the tests on Bash 3.2 and 5.3, `test/smoke-test` and `test/check-cli-arguments`.


License
-------

The software is licensed under an MIT style license. [Read full text.](LICENSE.md).
