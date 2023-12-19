**OverView of the Diagram**

<img width="1180" alt="Screen Shot 2023-12-18 at 7 29 08 PM" src="https://github.com/devils911/AWS-PROJECT-2/assets/87582730/17987b44-8658-4e58-8744-d67a81f9b0ee">

These are my 3 Objectives in this project
1. Remote connectivity using AWS Verified Access.
2. Remote connectivity using Amazon EC2 Instance Connect endpoints.
3. Remote connectivity using AWS Client VPN.

**Create EC2 Key Pair**

**On the Create key pair page:**
For Name enter ws-default-keypair
For Key pair type choose RSA
For Private key file format choose .pem
Choose Create key pair

**Go to CloudFormation and click on create stack and upload template file (with new resources)**
This is the Stack file 

[Setting up remote Access to VPC Resources in Cloudformation template](https://static.us-east-1.prod.workshops.aws/public/98f3afb9-715e-4223-be29-9b554dfb6d53/static/selfhostedworkshop.yaml)

**Click Next**
For stack name enter Setting-up-remote-Access
For this callbackURL enter your own domainname
EC2KeyPair is the pair we made earlier (ws-default-keypair)
Intstance type t3.micro
Click Next

1.Create Amazon Cognito users
2.Create AWS Verified Access trust provider using Amazon Cognito
3. Create AWS Verified Access Instance
4. Create AWS Verified Access Groups with basic policy
5. Create AWS Verified Access Endpoint
6. Update Amazon Route 53
7. Test the application

Create your Amazon Cognito User
