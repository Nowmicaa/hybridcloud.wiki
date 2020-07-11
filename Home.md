# **AWS VPC**
> AWS VPC (Virtual Private Cloud) is a network service(NaaS) provided by the Amazon Web Services to launch your own network and can use all the resources from the amazon.It's the similar architecture that you construct in your own datacentre.It is the networking layer for Amazon EC2.It is isolated from other VPCs in the AWS Cloud. You can launch your AWS resources, such as Amazon EC2 instances, into your VPC. You can specify an IP address range for the VPC, add subnets, associate security groups, and configure route tables.

![vpcarch](https://docs.aws.amazon.com/vpc/latest/userguide/images/vpc-endpoint-privatelink-diagram.png)

> You could access the VPC using four different methods:
* AWS Management Console 
* AWS CLI
* AWS SDKs
* Query API


***


### CREATING A VPC

here, you'll have to mention the range of IP for your VPC.We are going to implement it by using terraform.The below code helps us to create a VPC.You could also set tags of your own for easy management.

    provider "aws"{
        region = "ap-south-1"
        
    }

    resource "aws_vpc" "main" {
      cidr_block       = "192.152.0.0/16"
      instance_tenancy = "default"

      tags = {
        Name = "myvpc"
      }
    }



![createvpc](file:///C:/Users/Administrator/Pictures/Screenshots/Screenshot%20(15).png)



***

### CREATING SUBNET

    resource "aws_subnet" "private" {
      vpc_id     = "vpc-017bb73722cdff849"
      cidr_block = "192.152.1.0/24"

      tags = {
        Name = "private"
      }
    }


    resource "aws_subnet" "public" {
      vpc_id     = "vpc-017bb73722cdff849"
      cidr_block = "192.152.2.0/24"

      tags = {
        Name = "public"
      }
    }


***

### CREATING AN INTERNET GATEWAY

    resource "aws_internet_gateway" "gw" {
      vpc_id = "vpc-017bb73722cdff849"

      tags = {
        Name = "mygateway"
      }
    }


***

