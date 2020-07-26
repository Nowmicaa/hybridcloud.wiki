## AWS VPC[task 3 and 4 combined]


***
> Here in this task we are going to create a web portal with utmost security.We are going to use Wordpress and MySQL database server,where the database shoul not be accessible to the public due to the critical data present,whereas the wordpress is accessible to the clients.


![wr](https://i0.wp.com/comtechies.com/wp-content/uploads/2016/03/Setting-up-WordPress-on-Amazon-ec2.jpg?resize=725%2C430&ssl=1)
> AWS VPC (Virtual Private Cloud) is a network service(NaaS) provided by the Amazon Web Services to launch your own network and can use all the resources from the amazon.It's the similar architecture that you construct in your own datacentre.It is the networking layer for Amazon EC2.It is isolated from other VPCs in the AWS Cloud. You can launch your AWS resources, such as Amazon EC2 instances, into your VPC. You can specify an IP address range for the VPC, add subnets, associate security groups, and configure route tables.

![vpcarch](https://docs.aws.amazon.com/vpc/latest/userguide/images/vpc-endpoint-privatelink-diagram.png)

> You could access the VPC using four different methods:
* AWS Management Console 
* AWS CLI
* AWS SDKs
* Query API


***


### CREATING A VPC
![vp](https://docs.aws.amazon.com/vpc/latest/userguide/images/virtual-private-gateway-diagram.png)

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

***

### CREATING SUBNET
![h](https://i.pinimg.com/originals/3f/89/72/3f897292618f35df432af951e451682d.png)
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
    resource "aws_launch_template" "webserver" {
  
      name_prefix            = "wordpress"
      image_id               = "ami-00aa4671cbf840d82"
      instance_type          = "t3.micro"
      key_name               = "demokey"
      vpc_security_group_ids = "${aws_security_group.allow.id}"
      subnet_id = "${aws_subnet.puta.id}"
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

***

> In order to run these commands successfully we,ll have to validate it and check whether the plugins are suitable.So we could run the below commands.

`terraform init`

`terraform validate`

> We should save the above config file in the .tf format so, save them with extension .tf.,
> The below command runs the commands in the config files,

`terraform apply`

***
### TASK FOUR[ADDITIONAL]
Here we have a provision to attach a gateway to the private subnet to access the the internet it is referred to as the NAT gateway.We should have an elastic IP address to have a NAT gateway so, we should create an EIP.
the following config file helps us in creating a NAT gateway and EIP.

    resource "aws_eip" "elasip" {
      instance = "${aws_instance.sql.id}"
      vpc      = true
    }

    resource "aws_nat_gateway" "ngw" {
      allocation_id = "${aws_eip.elasip.id}"
      subnet_id     = "${aws_subnet.prta.id}"

      tags = {
        Name = "gw NAT"
      }
    }


***
Repeat the steps


`terraform init`

`terraform validate`

`terraform apply`
## OUTPUTS

![l](https://user-images.githubusercontent.com/66965307/87567727-42921580-c6e2-11ea-97d6-888cdc18019e.png)
![M](https://user-images.githubusercontent.com/66965307/87567953-838a2a00-c6e2-11ea-9e9d-48df25211e0c.png)
![K](https://user-images.githubusercontent.com/66965307/87567965-871db100-c6e2-11ea-813f-a314ae431e7f.png)



![final](https://user-images.githubusercontent.com/66965307/87567248-b1bb3a00-c6e1-11ea-8c2a-3296fec5499b.png)

> THIS TASK WAS ASSIGNED BY MR.VIMAL DAGA AS A PART OF THE HYBRID CLOUD COMPUTING TRAINING.I THANK HIM AND HIS TEAM FOR ALL THE EFFORTS TO ENHANCE THE KNOWLEDGE AND FOR INSPIRING US.

