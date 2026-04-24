## 🌐 AWS Custom VPC Infrastructure via CloudFormation
This repository contains the Infrastructure-as-Code (IaC) template used to deploy a fully customized, isolated networking environment on AWS. It moves away from "Default" settings to provide a secure, manual-style architecture through automation.
## 🏗️ Architecture Features

* VPC: Custom 10.0.0.0/16 network named MyIsolatedVPC.
* Subnet: A single Public Subnet (10.0.1.0/24) with auto-assign Public IP enabled.
* Internet Gateway (IGW): Attached and configured to bridge the VPC to the internet.
* Routing: Custom Route Table (PublicRT) specifically associated with the public subnet.
* Cloud-Native: Built using standard AWS CloudFormation syntax.

------------------------------
## 📄 CloudFormation YAML Template
Save this code as vpc-infrastructure.yaml and upload it to the AWS CloudFormation Console.

AWSTemplateFormatVersion: '2010-09-09'Description: 'Custom VPC infrastructure: VPC, Public Subnet, IGW, and Route Table.'
Resources:
```  # 1. Create the Virtual Private Cloud
  CustomVPC:
    Type: AWS::EC2::VPC
    Properties:
      CidrBlock: 10.0.0.0/16
      EnableDnsSupport: true
      EnableDnsHostnames: true
      Tags:
        - Key: Name
          Value: MyIsolatedVPC

  # 2. Create the Public Subnet
  CustomPublicSubnet:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref CustomVPC
      CidrBlock: 10.0.1.0/24
      MapPublicIpOnLaunch: true
      Tags:
        - Key: Name
          Value: MyCustomPublicSubnet

  # 3. Create and Attach the Internet Gateway
  CustomIGW:
    Type: AWS::EC2::InternetGateway
    Properties:
      Tags:
        - Key: Name
          Value: MyCustomIGW

  AttachIGW:
    Type: AWS::EC2::VPCGatewayAttachment
    Properties:
      VpcId: !Ref CustomVPC
      InternetGatewayId: !Ref CustomIGW

  # 4. Configure Routing
  PublicRouteTable:
    Type: AWS::EC2::RouteTable
    Properties:
      VpcId: !Ref CustomVPC
      Tags:
        - Key: Name
          Value: MyPublicRouteTable

  DefaultPublicRoute:
    Type: AWS::EC2::Route
    DependsOn: AttachIGW
    Properties:
      RouteTableId: !Ref PublicRouteTable
      DestinationCidrBlock: 0.0.0.0/0
      GatewayId: !Ref CustomIGW

  SubnetRTAssociation:
    Type: AWS::EC2::SubnetRouteTableAssociation
    Properties:
      SubnetId: !Ref CustomPublicSubnet
      RouteTableId: !Ref PublicRouteTable
Outputs:
  VpcID:
    Description: "ID of the newly created VPC"
    Value: !Ref CustomVPC
  SubnetID:
    Description: "ID of the Public Subnet"
    Value: !Ref CustomPublicSubnet

```
------------------------------
## 🚀 Deployment Instructions

   1. Login to the [AWS Management Console](https://console.aws.amazon.com/).
   2. Navigate to CloudFormation > Create Stack > With new resources (standard).
   3. Choose Upload a template file and select the YAML file above.
   4. Specify a stack name (e.g., MyNetworkingStack) and click Submit.
   5. Monitor the Events tab until the status reaches CREATE_COMPLETE.
# Screenshots:
Create Stack

<img width="691" height="298" alt="image" src="https://github.com/user-attachments/assets/a38106dc-ade5-4d25-ae02-97e6e0cbf611" />

Upload the YAML file

<img width="691" height="299" alt="image" src="https://github.com/user-attachments/assets/e5b42cca-607e-4c4d-9883-255686a9de9c" />
<img width="691" height="301" alt="image" src="https://github.com/user-attachments/assets/6c4aebca-d5fa-4a59-8538-910b2b7f3bf6" />

Provide Stack Details

<img width="691" height="285" alt="image" src="https://github.com/user-attachments/assets/8e485d06-ff9c-4c6b-97c8-a18b8f21009f" />

<img width="691" height="273" alt="image" src="https://github.com/user-attachments/assets/4c1eb7cb-0a22-4db4-8d29-ee61fb8b4a87" />

Resources created

<img width="691" height="299" alt="image" src="https://github.com/user-attachments/assets/876ecf6d-323e-43f0-abd3-3ac24c87f9a6" />

<img width="691" height="292" alt="image" src="https://github.com/user-attachments/assets/594fdebb-ca66-4cf2-ad47-faf6c6feaf1c" />

VPC created

<img width="691" height="212" alt="image" src="https://github.com/user-attachments/assets/6a34c963-bd4c-4700-a7e3-ab9d46633165" />


Subnets created

<img width="691" height="190" alt="image" src="https://github.com/user-attachments/assets/8cb8d061-8c35-41db-a20b-16822dd7fed3" />

Route Tables

<img width="691" height="284" alt="image" src="https://github.com/user-attachments/assets/331b04d3-f50f-428f-9e7b-207989e30b98" />

Route Tables

<img width="691" height="291" alt="image" src="https://github.com/user-attachments/assets/1b889669-cdcc-4012-b068-777847176120" />

Internet Gateway

<img width="691" height="274" alt="image" src="https://github.com/user-attachments/assets/2c595dd3-563b-4e3b-8160-a5f5ef4123d8" />

Security Group

<img width="691" height="296" alt="image" src="https://github.com/user-attachments/assets/9eb24783-36ec-4e4e-8f51-aad0ebddf8b4" />

Network NACLS'S

<img width="691" height="299" alt="image" src="https://github.com/user-attachments/assets/a6fe401b-e324-4f13-8c0a-e3e0cc7149f4" />




