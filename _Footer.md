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

'''python

AWSTemplateFormatVersion: 2010-09-09
Description: Creates 1 VPCs with 2 AZ, 2 Subnets, 1 NLB with EC2 as Target, 1 ALB with fixed response. This template includes an EC2 nginx web server in a single AZ with SSM Instance Profile.
             **WARNING** This template creates an Amazon EC2 instance. You will be billed for the AWS resources used if you create a stack from this template.
Parameters:  
  LatestAmiId:
    Description: Latest EC2 AMI from Systems Manager Parameter Store
    Type: 'AWS::SSM::Parameter::Value<AWS::EC2::Image::Id>'
    Default: '/aws/service/ami-amazon-linux-latest/amzn2-ami-hvm-x86_64-gp2'
  InstanceType:
    Description: WebServer EC2 instance type
    Type: String
    Default: t3.micro
  
  EC2KeyPair:
    Description: EC2 SSH Keypair name
    Type: String

  CallbackURLs:
    Description: Enter Call Back URL e.q https://hr.<yourdomain.com>
    Type: String


Resources:
  #role for EC2 instances for systems manager
  EC2InstanceRole:
    Type: 'AWS::IAM::Role'
    Properties:
      RoleName: ANFWEC2InstanceRole
      AssumeRolePolicyDocument:
        Version: 2012-10-17
        Statement:
          - Effect: Allow
            Principal:
              Service:
                - ec2.amazonaws.com
            Action:
              - 'sts:AssumeRole'
      Path: /
      # The managed policy to allows the EC2 access to SSM permissions
      ManagedPolicyArns:
        - arn:aws:iam::aws:policy/service-role/AmazonEC2RoleforSSM

  EC2InstanceProfile:
    Type: AWS::IAM::InstanceProfile
    Properties:
      Path: "/"
      Roles:
        - !Ref EC2InstanceRole

  #role for Lambda
  ApplicationLambdaExecutionRole:
    Type: 'AWS::IAM::Role'
    Properties:
      AssumeRolePolicyDocument:
        Version: '2012-10-17'
        Statement:
          - Effect: Allow
            Principal:
              Service: lambda.amazonaws.com
            Action: sts:AssumeRole
      Policies:
        - PolicyName: LambdaBasicPolicy
          PolicyDocument:
            Version: '2012-10-17'
            Statement:
              - Effect: Allow
                Action:
                  - logs:CreateLogGroup
                  - logs:CreateLogStream
                  - logs:PutLogEvents
                Resource: '*'
    
  # Prod VPC Deployment for the AWS Network Firewall
  WorkshopVPC:
    Type: AWS::EC2::VPC
    Properties:
      EnableDnsSupport: 'true'
      EnableDnsHostnames: 'true'
      CidrBlock: 10.0.0.0/16
      Tags:
        - Key: Name
          Value: "Remote Access workshop VPC"
  
  WorkshopPrivateRouteTable:
    Type: AWS::EC2::RouteTable
    Properties:
      VpcId: !Ref WorkshopVPC
      Tags:
        - Key: Name
          Value: Workshop Route Table

  WorkshopPrivateSubnetELB1a:
    Type: AWS::EC2::Subnet
    Properties:
      #AvailabilityZone: !Ref AvailabilityZoneSelection1
      AvailabilityZone:
        Fn::Select:
        - 0
        - Fn::GetAZs:
            Ref: AWS::Region        
      CidrBlock: 10.0.1.0/24
      MapPublicIpOnLaunch: false
      Tags:
        - Key: Name
          Value: Application Subnet ELB-1
      VpcId: !Ref WorkshopVPC

  WorkshopPrivateRouteTableAssociation:
    Type: AWS::EC2::SubnetRouteTableAssociation
    Properties:
      SubnetId: !Ref WorkshopPrivateSubnetELB1a
      RouteTableId: !Ref WorkshopPrivateRouteTable

  WorkshopPrivateSubnetELB1b:
    Type: AWS::EC2::Subnet
    Properties:
      #AvailabilityZone: !Ref AvailabilityZoneSelection2
      AvailabilityZone:
        Fn::Select:
        - 1
        - Fn::GetAZs:
            Ref: AWS::Region        
      CidrBlock: 10.0.3.0/24
      MapPublicIpOnLaunch: false
      Tags:
        - Key: Name
          Value: Application Subnet ELB-2
      VpcId: !Ref WorkshopVPC

  WorkshopPrivateRouteTableAssociation2:
    Type: AWS::EC2::SubnetRouteTableAssociation
    Properties:
      SubnetId: !Ref WorkshopPrivateSubnetELB1b
      RouteTableId: !Ref WorkshopPrivateRouteTable    

  WorkshopPrivateSubnetEC21a:
    Type: AWS::EC2::Subnet
    Properties:
      #AvailabilityZone: !Ref AvailabilityZoneSelection1
      AvailabilityZone:
        Fn::Select:
        - 0
        - Fn::GetAZs:
            Ref: AWS::Region        
      CidrBlock: 10.0.5.0/28
      MapPublicIpOnLaunch: false
      Tags:
        - Key: Name
          Value: EC2 Subnet-1a
      VpcId: !Ref WorkshopVPC

  WorkshopPrivateRouteTableAssociationEC21a:
    Type: AWS::EC2::SubnetRouteTableAssociation
    Properties:
      SubnetId: !Ref WorkshopPrivateSubnetEC21a
      RouteTableId: !Ref WorkshopPrivateRouteTable     

  WorkshopPrivateSubnetEC21b:
    Type: AWS::EC2::Subnet
    Properties:
      #AvailabilityZone: !Ref AvailabilityZoneSelection2
      AvailabilityZone:
        Fn::Select:
        - 1
        - Fn::GetAZs:
            Ref: AWS::Region        
      CidrBlock: 10.0.5.16/28
      MapPublicIpOnLaunch: false
      Tags:
        - Key: Name
          Value: EC2 Subnet-1b
      VpcId: !Ref WorkshopVPC

  WorkshopPrivateRouteTableAssociationEC21b:
    Type: AWS::EC2::SubnetRouteTableAssociation
    Properties:
      SubnetId: !Ref WorkshopPrivateSubnetEC21b
      RouteTableId: !Ref WorkshopPrivateRouteTable     


  WorkshopPrivateSubnetRDS1a:
    Type: AWS::EC2::Subnet
    Properties:
      #AvailabilityZone: !Ref AvailabilityZoneSelection1
      AvailabilityZone:
        Fn::Select:
        - 0
        - Fn::GetAZs:
            Ref: AWS::Region        
      CidrBlock: 10.0.2.0/24
      MapPublicIpOnLaunch: false
      Tags:
        - Key: Name
          Value: RDS Subnet-1
      VpcId: !Ref WorkshopVPC

  WorkshopPrivateRouteTableAssociationRDS1a:
    Type: AWS::EC2::SubnetRouteTableAssociation
    Properties:
      SubnetId: !Ref WorkshopPrivateSubnetRDS1a
      RouteTableId: !Ref WorkshopPrivateRouteTable 


  WorkshopPrivateSubnetRDS1b:
    Type: AWS::EC2::Subnet
    Properties:
      #AvailabilityZone: !Ref AvailabilityZoneSelection2
      AvailabilityZone:
        Fn::Select:
        - 1
        - Fn::GetAZs:
            Ref: AWS::Region      
      CidrBlock: 10.0.4.0/24
      MapPublicIpOnLaunch: false
      Tags:
        - Key: Name
          Value: RDS Subnet-2
      VpcId: !Ref WorkshopVPC

  WorkshopPrivateRouteTableAssociationRDS1b:
    Type: AWS::EC2::SubnetRouteTableAssociation
    Properties:
      SubnetId: !Ref WorkshopPrivateSubnetRDS1b
      RouteTableId: !Ref WorkshopPrivateRouteTable 

  WorkshopPrivateSubnetVPN1a:
    Type: AWS::EC2::Subnet
    Properties:
      #AvailabilityZone: !Ref AvailabilityZoneSelection1
      AvailabilityZone:
        Fn::Select:
        - 0
        - Fn::GetAZs:
            Ref: AWS::Region      
      CidrBlock: 10.0.7.0/24
      MapPublicIpOnLaunch: false
      Tags:
        - Key: Name
          Value: Client VPN Subnet-1
      VpcId: !Ref WorkshopVPC

  WorkshopPrivateRouteTableAssociationVPN1a:
    Type: AWS::EC2::SubnetRouteTableAssociation
    Properties:
      SubnetId: !Ref WorkshopPrivateSubnetVPN1a
      RouteTableId: !Ref WorkshopPrivateRouteTable 

  WorkshopPrivateSubnetVPN1b:
    Type: AWS::EC2::Subnet
    Properties:
      #AvailabilityZone: !Ref AvailabilityZoneSelection2
      AvailabilityZone:
        Fn::Select:
        - 1
        - Fn::GetAZs:
            Ref: AWS::Region        
      CidrBlock: 10.0.8.0/24
      MapPublicIpOnLaunch: false
      Tags:
        - Key: Name
          Value: Client VPN Subnet-2
      VpcId: !Ref WorkshopVPC

  WorkshopPrivateRouteTableAssociationVPN1b:
    Type: AWS::EC2::SubnetRouteTableAssociation
    Properties:
      SubnetId: !Ref WorkshopPrivateSubnetVPN1b
      RouteTableId: !Ref WorkshopPrivateRouteTable 

#Security Groups
  AVASecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupName: "AVA Workshop Security Group"
      GroupDescription: "Allow All traffic from 0.0.0.0/0"
      VpcId: !Ref WorkshopVPC
      SecurityGroupEgress:
        - IpProtocol: -1         
          CidrIp: 0.0.0.0/0
      SecurityGroupIngress:
        - IpProtocol: tcp          
          FromPort: 443
          ToPort: 443
          CidrIp: 0.0.0.0/0

  ELBSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupName: "ELB Workshop Security Group"
      GroupDescription: "Allow HTTP traffic from 10.0.0.0/16"
      VpcId: !Ref WorkshopVPC
      SecurityGroupEgress:
        - IpProtocol: -1          
          CidrIp: 0.0.0.0/0
      SecurityGroupIngress:
        - IpProtocol: tcp          
          FromPort: 80
          ToPort: 80          
          CidrIp: 10.0.0.0/16         

  EC2InstanceSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupName: "Workshop EC2 Instance Security Group"
      GroupDescription: "EC2 Instance Security Group"
      VpcId: !Ref WorkshopVPC
      SecurityGroupIngress:
        - IpProtocol: tcp          
          FromPort: 22
          ToPort: 22
          CidrIp: 10.0.0.0/16 
      SecurityGroupEgress:
        - IpProtocol: -1          
          CidrIp: 0.0.0.0/0          

  EC2ConnectSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupName: "Workshop EC2 Instance Connect Endpoint Security Group"
      GroupDescription: "EC2 Instance Connect Endpoint Security Group"
      VpcId: !Ref WorkshopVPC
      SecurityGroupEgress:
        - IpProtocol: tcp          
          FromPort: 22
          ToPort: 22
          SourceSecurityGroupId: !GetAtt EC2InstanceSecurityGroup.GroupId   

  RDSSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupName: "Workshop RDS Security Group"
      GroupDescription: "Allow traffic for port XX with-in VPC only"
      VpcId: !Ref WorkshopVPC
      SecurityGroupIngress:
        - IpProtocol: -1          
          CidrIp: 10.0.0.0/16
      SecurityGroupEgress:
        - IpProtocol: -1          
          CidrIp: 0.0.0.0/0          

# EC2 - EC2 Instance for EC2 Connect Endpoint
  EC2ConnectInstance:
    Type: AWS::EC2::Instance
    Properties:
      ImageId: !Ref LatestAmiId
      InstanceType: !Ref InstanceType
      KeyName: !Ref EC2KeyPair
      NetworkInterfaces:
        - DeviceIndex: 0        
          SubnetId: !Ref WorkshopPrivateSubnetEC21a
          GroupSet:
            - !Ref EC2InstanceSecurityGroup
      Tags:
        - Key: Name
          Value: "EC2 Instance Connect Endpoint Instance"            

#HRApplicationALB
  ALBLambdaPermission:
    Type: AWS::Lambda::Permission
    Properties:
      Action: lambda:InvokeFunction
      FunctionName: !GetAtt ApplicationLambdaFunction.Arn
      Principal: elasticloadbalancing.amazonaws.com      
      SourceArn: !Sub "arn:aws:elasticloadbalancing:${AWS::Region}:${AWS::AccountId}:targetgroup/MyTargetGroup/*" # Rather than !Ref ALBTargetGroup


  LambdaTargetGroup:
    DependsOn: ALBLambdaPermission  
    Type: 'AWS::ElasticLoadBalancingV2::TargetGroup'
    Properties:
      Name: MyTargetGroup
      TargetType: lambda
      Targets:
        - Id: !GetAtt ApplicationLambdaFunction.Arn

  HRALBListener:
    Type: AWS::ElasticLoadBalancingV2::Listener
    Properties:
      DefaultActions:
         - Type: forward
           TargetGroupArn: !Ref LambdaTargetGroup      
      LoadBalancerArn: !Ref HRApplicationLoadBalancer
      Port: 80
      Protocol: HTTP

  HRApplicationLoadBalancer:
    Type: AWS::ElasticLoadBalancingV2::LoadBalancer
    Properties:
      Scheme: internal
      Subnets:
      - !Ref WorkshopPrivateSubnetELB1a
      - !Ref WorkshopPrivateSubnetELB1b
      SecurityGroups:
        - !GetAtt ELBSecurityGroup.GroupId



## Create a random generated password and store it as a secret
  secretRDSMasterUser:
    Type: AWS::SecretsManager::Secret
    Properties:
      Description: !Sub "Master user credentials for ${AWS::StackName}-cluster"
      GenerateSecretString:
        SecretStringTemplate: '{"username": "admin"}'
        GenerateStringKey: 'password'
        PasswordLength: 10
        ExcludeCharacters: '"@/\$`&_,{}[]~+=|;:^*-()'
      Tags:
        - Key: Name
          Value: Workshop-secret


## Create secret manager attachment to RDS

  SecretRDSInstanceAttachment:
    Type: 'AWS::SecretsManager::SecretTargetAttachment'
    Properties:
      SecretId: !Ref secretRDSMasterUser
      TargetId: !Ref WorkshopDBInstance
      TargetType: 'AWS::RDS::DBInstance'

# RDS Database
  WorkshopDBSubnetGroup:
    Type: 'AWS::RDS::DBSubnetGroup'
    Properties:
      DBSubnetGroupDescription: Subnet group for RDS Multi-AZ deployment
      SubnetIds:
        - !Ref WorkshopPrivateSubnetRDS1a
        - !Ref WorkshopPrivateSubnetRDS1b

  WorkshopDBInstance:
    Type: 'AWS::RDS::DBInstance'
    Properties:
      AllocatedStorage: 20
      BackupRetentionPeriod: 0
      DBInstanceClass: db.t2.micro
      Engine: mysql
      EngineVersion: 5.7
      MasterUsername: !Join ['', ['{{resolve:secretsmanager:', !Ref secretRDSMasterUser, ':SecretString:username}}' ]]
      MasterUserPassword: !Join ['', ['{{resolve:secretsmanager:', !Ref secretRDSMasterUser, ':SecretString:password}}' ]]
      MultiAZ: true
      DBName: MyDatabase
      VPCSecurityGroups:
        - !Ref RDSSecurityGroup
      DBSubnetGroupName: !Ref WorkshopDBSubnetGroup
      StorageType: gp2

  UserPool:
    Type: AWS::Cognito::UserPool
    Properties:
      UserPoolName: MyUserPool
      UsernameAttributes:
        - email
      AutoVerifiedAttributes:
        - email
      Policies:
        PasswordPolicy:
          MinimumLength: 8
      Schema:
        - Name: email
          AttributeDataType: String
          Mutable: true
          Required: true

  UserPoolClient:
    Type: AWS::Cognito::UserPoolClient
    Properties:
      UserPoolId: !Ref UserPool
      ClientName: MyAppClient
      GenerateSecret: true
      AllowedOAuthFlows:
        - code
      AllowedOAuthFlowsUserPoolClient: true
      AllowedOAuthScopes:
        - openid
        - email
        - profile
      CallbackURLs: 
        - !Ref CallbackURLs                  
      SupportedIdentityProviders:
        - COGNITO
      PreventUserExistenceErrors: ENABLED

  UserPoolDomain:
    Type: AWS::Cognito::UserPoolDomain
    Properties:
      Domain: !Select [4, !Split [':', !Sub "${AWS::StackId}"]]
      UserPoolId: !Ref UserPool

  ApplicationLambdaFunction:
    Type: 'AWS::Lambda::Function'
    Properties:
      Runtime: python3.7
      Timeout: '300'
      Handler: index.handler
      Role: !GetAtt ApplicationLambdaExecutionRole.Arn
      Code:
        ZipFile: !Sub
          - |-
            #!/usr/bin/env python3

            import json

            def handler(event, context):
                response = {
                    "statusCode": 200,
                    "headers": {
                        "Content-Type": "text/html",
                    },
                    "body": '''
                        <!DOCTYPE html>
                        <html>
                        <head>
                          <title>Welcome to HR Application</title>
                          <style>
                              body 
                              {
                                  display: flex;
                                  justify-content: center;
                                  align-items: center;
                                  height: 100vh;
                                  margin: 0;
                                  background-color: #f0f0f0;
                              }
                              h1 
                              {
                                  color: blue;
                              } 
                          </style>
                        </head>
                        <body>
                            <h1>Welcome to the HR Application</h1>
                        </body>
                        </html>
                    ''',
                }                
                return response
          - stack_name: !Ref 'AWS::StackName'          
'''
