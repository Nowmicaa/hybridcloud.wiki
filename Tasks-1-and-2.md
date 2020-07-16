## CREATING AN APPLICATION USING TERRAFORM[task 1 and 2 combined]

![q](https://miro.medium.com/max/1364/0*2ui893KAwAT_F9wz.gif)


To create an application we need an OS,we get this resource from the AWS EC2 instance.In order to secure it and for further access we create a keypair.We  set restrictions to the instace by adding ingress and egress rules via the resource,security groups.

***
### CONFIGURING AND CREATING A KEY PAIR

    provider "aws"{
        region = "ap-south-1"
        
    }


    resource "tls_private_key" "pass1" {
      algorithm   = "RSA"
      rsa_bits = "4096"
    }

    resource "local_file" "pass2"{
       content = "${tls_private_key.pass1.private_key_pem}"
       filename = "pass.pem"
    }

    resource "aws_key_pair" "pass3"{
       key_name = "taskkey"
       public_key = "${tls_private_key.pass1.public_key_openssh}"
    }


***

### CREATING A SECURITY GROUP

