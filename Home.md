Welcome to the FireboxCloudAutomation wiki! 

Note, this repo is a work in progress.

What's the point? [Security Automation](https://www.secplicity.org/2017/04/21/how-can-automation-improve-security/) helps prevent security problems caused by human error. This is an automated deployment of a FireboxCloud in an AWS account. The goal is to develop a secure way to manage security appliances on AWS. This same code could be modified to deploy any type of security appliance, application or system. This code is written in bash specifically for people who are comfortable using bash to get an idea how to create automated deployments on AWS. Check out all the [AWS tools](https://aws.amazon.com/tools/) that support many different programming languages.

This is what we are creating, in code instead of pushing buttons:
[Firebox Cloud Automation](http://websitenotebook.blogspot.com/2017/05/firebox-cloud-automation.html)

To download and run this code, refer to [README.md](https://github.com/tradichel/FireboxCloudAutomation/blob/master/README.md)

Files:

* [run.sh](https://github.com/tradichel/FireboxCloudAutomation/blob/master/code/run.sh) - runs the code with one of three parameters: create, update, delete

* [/execute](https://github.com/tradichel/FireboxCloudAutomation/tree/master/code/execute) directory has the code that executes the [CloudFormation](https://aws.amazon.com/cloudformation/) templates

* [/resources](https://github.com/tradichel/FireboxCloudAutomation/tree/master/code/resources) directory has the CloudFormation templates or in other words the data that describes what will be deployed.

Here's what the code creates:

* [VPC](https://aws.amazon.com/vpc/) : A virtual private network with a specific CIDR block specified 

* [Internet Gateway](http://docs.aws.amazon.com/AmazonVPC/latest/UserGuide/VPC_Internet_Gateway.html) to allow Internet traffic to and from the Firebox Cloud

* [Subnets](http://docs.aws.amazon.com/AmazonVPC/latest/UserGuide/VPC_Subnets.html) - A private subnet for AWS resources not directly accessible from Internet, a public subnet for the Firebox Cloud, a management subnet for management resources that can access the Firebox CLI.

* [Security Groups](http://docs.aws.amazon.com/AmazonVPC/latest/UserGuide/VPC_SecurityGroups.html) for the Firebox Cloud and Management Host/Lambda. Separate security groups can be created for private hosts.

* [Elastic IP Address](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/elastic-ip-addresses-eip.html) for our Firebox Cloud. The IP address can be detached and re-attached to different [EC2 Instances (AWS virtual machines)](https://aws.amazon.com/ec2/).

* [Public and Private Elastic Network Interfaces for our Firebox Cloud](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-eni.html) The public ENI is associated with our public subnet, the private ENI is associated with the private subnet.

* [Firebox Cloud](https://www.watchguard.com/wgrd-products/virtual-and-cloud/firebox-cloud?utm_source=teriradichel&utm_medium=Twitter&utm_campaign=tweety) - Pay as you go [AMI](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AMIs.html) by default, but you can change this to the BYOL (bring your own license) option if you have a license. The instance size is T2.micro by default. You can change this to C4.large and up also if you want. The two ENIs are associated with the Firebox Cloud and the Elastic IP address.

* [NAT route](http://docs.aws.amazon.com/AmazonVPC/latest/UserGuide/VPC_Scenario2.html) - basically we have to add our Firebox Instance ID into the VPC route table so traffic will flow through it as explained in the linked document. This is one of multiple ways to deploy a Firebox on AWS.

* [CLI Networking](https://www.watchguard.com/wgrd-help/documentation/xtm) The CLI documentation can be found on the WatchGuard documentation page. In order to access the CLI we need to open port 4118. This network architecture is designed to only open this port to the management network. 

* [S3 bucket](https://aws.amazon.com/s3/) to hold the SSH key, otherwise known as an EC2 Key Pair on AWS, that will be used to configure the WatchGuard Firebox using the CLI. 

* [IAM Roles](http://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html) - one for a lambda function that will access our S3 bucket to get the key used to access the Firebox Cloud CLI and one that is used by the AWS log service.

* [S3 bucket policy](http://docs.aws.amazon.com/AmazonS3/latest/dev/using-iam-policies.html) which limits uploading files to an admin user with MFA activated, coming from a specific IP range. Additionally this policy allows the lambda role we just created to read files. 

* [VPC Flow Logs](http://docs.aws.amazon.com/AmazonVPC/latest/UserGuide/flow-logs.html) log netflow-like traffic to [CloudWatch](https://aws.amazon.com/cloudwatch/) Amazon's monitoring service. This could be useful to compare to our Firebox Cloud logs and to troubleshoot network issues.