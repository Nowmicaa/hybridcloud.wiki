
***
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

    resource "aws_security_group" "sgt1" {
      name        = "allow_tls"
      description = "Allow inbound traffic"
      vpc_id      = "vpc-19e7fa71"

      ingress {
        description = "TLS from VPC"
        from_port   = 80
        to_port     = 80
        protocol    = "http"
        cidr_blocks = ["0.0.0.0/0"]
      }

      egress {
        from_port   = 0
        to_port     = 0
        protocol    = "-1"
        cidr_blocks = ["0.0.0.0/0"]
      }

      tags = {
        Name = "mysg"
      }
    }


***
### CREATING AN INSTANCE

    resource "aws_instance" "web" {
      ami           = "ami-0732b62d310b80e97"
      instance_type = "t2.micro"
      key_name = "task"
      security_groups = "${aws_security_group.sgt1.id}"
      connection {
        type     = "ssh"
        user     = "ec2-user"
        private_key = "${tls_private_key.pass1.private_key_pem}"
        host     = "${aws_instance.web.public_ip}"

      }
      provisioner "remote-exec" {
        inline = [
      "sudo yum install httpd git -y",
      "sudo service httpd start",
      
    ]
}

      tags = {
        Name = "task"
      }
      
    }

***

### CREARING AN EBS VOLUME AND ATTACHING IT TO THE INSTANCE

    resource "aws_ebs_volume" "example" {
      availability_zone = "ap-south-1a"
      size              = 10
  
      tags = {
        Name = "taskebs"
      }
    }

    resource "aws_volume_attachment" "ebs_att" {
      device_name = "dev/sdf"
      volume_id   = "${aws_ebs_volume.example.id}"
      instance_id = "${aws_instance.web.id}"
      force_detach = true
    }

***

### MOUNTING AN EBS VOLUME

    resource "null_resource" "null"{
      depends_on = ["aws_volume_attachment.ebs_att"]
      connection {
        type     = "ssh"
        user     = "ec2-user"
        private_key = "${tls_private_key.pass1.private_key_pem}"
        host     = "${aws_instance.web.public_ip}"

      }



    provisioner "remote-exec" {
        inline = [
          "sudo mkfs.ext4  /dev/xvdf",
          "sudo mount /dev/xvdf /var/www/html",
          "sudo rm -rf /var/www/html/*"
          "sudo git clone https://https://github.com/Nowmicaa/hybridcloud/blob/master/sampleweb.git /var/www/html/"
        ]
    }
        
### CREATING AN S3 BUCKET AND ADDING IMAGES TO IT

    resource "aws_s3_bucket" "bucket" {
      bucket = "mybucket"
      acl    = "public-read"

      versioning {
        enabled = true
      }
    }


    //adding file to s3 bucket

    resource "aws_s3_bucket_object" "object" {
      bucket = "mybucket"
      key    = "picture"
      source = "C:/Users/Administrator/Downloads/beagle.jpg"
      acl = "public_read"

    }


***

### ACCESS IDENTITY
   

    resource "aws_cloudfront_origin_access_identity" "origin_access_identity" {
      comment = "comments"
    }

***

### CREATING CLOUDFRONT

    resource "aws_cloudfront_distribution" "distribution" {
      origin {
        domain_name = "${aws_s3_bucket.bucket.bucket_regional_domain_name}"
        origin_id   = "${aws_s3_bucket.bucket.id}"

        s3_origin_config {
          origin_access_identity = "origin-access-identity/cloudfront/ABCDEFG1234567"
        }
      }

      enabled             = true
      is_ipv6_enabled     = true
      comment             = "comments"
  
  

      default_cache_behavior {
        allowed_methods  = ["DELETE", "GET", "HEAD", "OPTIONS", "PATCH", "POST", "PUT"]
        cached_methods   = ["GET", "HEAD"]
        target_origin_id = "${aws_s3_bucket.bucket.id}"

        forwarded_values {
           query_string = false

           cookies {
             forward = "none"
          }
        }

        viewer_protocol_policy = "allow-all"
        min_ttl                = 0
        default_ttl            = 3600
        max_ttl                = 86400
      }
     restrictions {
        geo_restriction {
          restriction_type = "whitelist"
          locations        = ["IN"]
        }
      }

      tags = {
        Name = "distribution"
      }

       viewer_certificate {
         cloudfront_default_certificate = true
      }


***
### CREATION OF EFS AND MOUNTING IT

resource "aws_efs_file_system" "file" {
  creation_token = "myproduct"

  tags = {
    Name = "MyProduct"
  }
}


resource "aws_efs_mount_target" "mount" {
  file_system_id = aws_efs_file_system.file.id
  subnet_id      = aws_subnet.alpha.id
}

resource "aws_vpc" "foo" {
  cidr_block = "10.0.0.0/16"
}

resource "aws_subnet" "alpha" {
  vpc_id            = aws_vpc.foo.id
  availability_zone = "ap-south-1a"
  cidr_block        = "10.0.1.0/24"
}

