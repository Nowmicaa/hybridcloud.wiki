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

### CREATING SECURITY GROUPS

Here we are going to create separate security groups for the webserver as well as MySQL

    resource "aws_security_group" "allow_tls" {
      name        = "sg1"
      description = "Allow TLS inbound traffic"
      vpc_id      = "${aws_vpc.tv.id}"

      ingress {
        description = "TLS from VPC"
        from_port   = 22
        to_port     = 22
        protocol    = "tcp"
        cidr_blocks = [aws_subnet.puta.cidr_block]
      }

      egress {
        from_port   = 0
        to_port     = 0
        protocol    = "-1"
        cidr_blocks = ["0.0.0.0/0"]
      }

      tags = {
        Name = "allow_tls"
      }
    }



    resource "aws_security_group" "allow" {
      name        = "sg2"
      description = "Allow TLS inbound traffic"
      vpc_id      = "${aws_vpc.tv.id}"

     ingress {
        description = "allow https"
        from_port   = 443
        to_port     = 443
        protocol    = "tcp"
        cidr_blocks = ["0.0.0.0/0"]
      }

    ingress {
        description = "allow http"
        from_port   = 80
        to_port     = 80
        protocol    = "tcp"
        cidr_blocks = ["0.0.0.0/0"]
      }

    egress {
        from_port   = 0
        to_port     = 0
        protocol    = "-1"
        cidr_blocks = ["0.0.0.0/0"]
      }

      tags = {
        Name = "wordpress securitygroup"
      }
    }

***

### CREATNG ROUTE TABLE AND ASSOCIATING IT WITH PUBLIC SUBNET

     resource "aws_route_table" "rt" {
      vpc_id = "${aws_vpc.tv.id}"

      route {
        cidr_block = "0.0.0.0/0"
        gateway_id = "${aws_internet_gateway.gw.id}"
      }

  
      tags = {
        Name = "taskroutetable"
      }
    }




    resource "aws_route_table_association" "a" {
      subnet_id      = "${aws_subnet.puta.id}"
      route_table_id = "${aws_route_table.rt.id}"
    }


***

### CREATING SEPARATE INSTANCES FOR WORDPRESS AND MySQL 

    resource "aws_instance" "webserver" {
      ami           = "ami-08706cb5f68222d09"
      instance_type = "t2.micro"
      key_name = "demokey"
      vpc_security_group_ids = "${aws_security_group.allow.id}"
      subnet_id = "${aws_subnet.puta.id}"
      tags = {
        Name = "wordpress"
      }
      provisioner "remote-exec" {
        inline = [
          "sudo yum install httpd php git -y",
          "sudo systemctl restart httpd",
          "sudo systemctl enable httpd"
        ]
      }

    }




    resource "aws_instance" "sql" {
      ami           = "ami-08706cb5f68222d09"
      instance_type = "t2.micro"
      key_name = "demokey"
      vpc_security_group_ids = "${aws_security_group.allow_tls.id}"
      subnet_id = "${aws_subnet.prta.id}"
      tags = {
        Name = "mysql"
      }
    }



