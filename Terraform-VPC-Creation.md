HashiCorp Terraform is an infrastructure as code tool that lets you define both cloud technologies like AWS, Google, Azure and on-prem resources in human-readable configuration files that you can version, reuse, and share. 

# How to Install Terraform

Create an IAM user on your AWS console that have access to create the required resources.
Create a dedicated directory where you can create terraform configuration files.
Download Terraform, click here [Terraform](https://www.terraform.io/downloads.html).
Install Terraform, click here [Terraform installation](https://learn.hashicorp.com/tutorials/terraform/install-cli?in=terraform/aws-get-started)
Use the following command to install Terraform

_wget https://releases.hashicorp.com/terraform/0.15.3/terraform_0.15.3_linux_amd64.zip_

_unzip terraform_0.15.3_linux_amd64.zip _

_ls -l_
_-rwxr-xr-x 1 root root 79991413 May  6 18:03 terraform  <<=======_

_-rw-r--r-- 1 root root 32743141 May  6 18:50 terraform_0.15.3_linux_amd64.zip_

_mv terraform /usr/bin/_

_which terraform _

_/usr/bin/terraform_

_The core Terraform workflow Diagram :_

_![image](https://github.com/Nisi-Chandra/Terraform/assets/134756912/79c1a4b5-8253-4399-9322-2a29a3839382)_


# Lets create a VPC with WordPress Installation using Terraform Code.


First we can create  provider.tf file  for initializing the provider : 

Note : The terraform files must be created with .tf extension.

# Provider.tf file 

provider "aws" {
  region     = var.region
  access_key = var.access_key
  secret_key = var.secret_key
}



Now we can declare the required variables : 


# Variables Declaration : Variables.tf


variable "vpc_cidr_block" {
  description = "Name of project name"
  default     = "172.16.0.0/16"
}


variable "region" {
  default = "ap-south-1"
}

variable "access_key" {
  default = "your_access_key"
}

variable "secret_key" {
  default = "your_secret_key"
}

variable "private_zone_name" {
  default = "nisichandra.local"
}

variable "public_zone_name" {
  default = "nisichandra.in"
}
variable "project_name" {
  description = "project_name"
  default     = "zomato"
}

variable "project_environment" {
  description = "Name of project environment"
  default     = "dev"
}

variable "ami-id" {
  description = "Project-ami"
  type        = string
  default     = "ami-057752b3f1d6c4d6c"
}


variable "instance_type" {
  description = "instance type"
  type        = string
  default     = "t2.micro"
}

variable "availability_zone" {
  default = "ap-south-1"
}


variable "enable_natgw" {
  type    = bool
  default = true
}
variable "enable_nat" {
  type    = bool
  default = true
}

Datasource file : datasource.tf

Now we will see the the datasource declarations : 

 
data "aws_route53_zone" "selected" {
  name         = var.public_zone_name
  private_zone = false
}
data "aws_availability_zones" "available" {
  state = "available"
}

 

Main.tf
======
# VPC Creation : Lets create a VPC with public and private Subnets for a secured environment.



resource "aws_vpc" "vpc" {
  cidr_block           = var.vpc_cidr_block
  instance_tenancy     = "default"
  enable_dns_hostnames = true
  tags = {
    Name    = "${var.project_name}-${var.project_environment}"
    project = var.project_name
    Env     = var.project_environment
  }
}



# Internet gateway Creation : Creating Internet Gateway for VPC


resource "aws_internet_gateway" "igw" {
  vpc_id = aws_vpc.vpc.id

  tags = {
    Name    = "${var.project_name}-${var.project_environment}"
    project = var.project_name
    Env     = var.project_environment
  }
}


# Subnet creation -public : Creating 3 Public Subnets using count. Count is a meta-argument defined by the Terraform language. It can be used with modules and with every resource type.
 

resource "aws_subnet" "public" {
  count                   = 3
  vpc_id                  = aws_vpc.vpc.id
  cidr_block              = cidrsubnet(var.vpc_cidr_block, 3, count.index)
  map_public_ip_on_launch = true
  availability_zone       = data.aws_availability_zones.available.names[count.index]
  tags = {
    Name    = "${var.project_name}-${var.project_environment}-public${count.index + 1}"
    project = var.project_name
    Env     = var.project_environment
  }
}


# Subnet creation -private :  Creating 3 Private Subnets using count.



resource "aws_subnet" "private" {
  count                   = 3
  vpc_id                  = aws_vpc.vpc.id
  cidr_block              = cidrsubnet(var.vpc_cidr_block, 3, count.index + 3)
  map_public_ip_on_launch = false
  availability_zone       = data.aws_availability_zones.available.names[count.index]
  tags = {
    Name    = "${var.project_name}-${var.project_environment}-private${count.index + 1}"
    project = var.project_name
    Env     = var.project_environment
  }
}


# Elastic IP creation :  Sometimes, the private network wont require a public internet connectivity. So, if variable value "enable_natgw"- boolean is true,  Elastic IP will be created.

resource "aws_eip" "nat" {
  count  = var.enable_natgw == true ? 1 : 0 
## if variable enable_natgw == true, then count value will be 1 and hence resource will be created.
  domain = "vpc"
  tags = {
    Name    = "${var.project_name}-${var.project_environment}-Natgw"
    project = var.project_name
    Env     = var.project_environment
  }
}


# NAT Gateway creation : Creating NAT Gateway for VPC Based on aws_nat_gateway value 

resource "aws_nat_gateway" "nat" {
  count         = var.enable_natgw == true ? 1 : 0 

## if variable enable_natgw == false, then count value will be 0  and hence resource will not be created.

  allocation_id = aws_eip.nat[0].id
  subnet_id     = aws_subnet.public[1].id

  tags = {
    Name    = "${var.project_name}-${var.project_environment}"
    project = var.project_name
    Env     = var.project_environment
  }

  # To ensure proper ordering, it is recommended to add an explicit dependency
  # on the Internet Gateway for the VPC.
  depends_on = [aws_internet_gateway.igw]
}


# In Private route table, the Internet connectivity route [0.0.0.0/0 ] is adding based on enable_natgw value.

resource "aws_route" "r" {
  count = var.enable_natgw == true ? 1 : 0
  route_table_id              = aws_route_table.private.id
 destination_cidr_block = "0.0.0.0/0"
  nat_gateway_id              = aws_nat_gateway.nat[0].id
}

# Route table creation - Public : Creating Public Route table for internet_gateway and adding routes


resource "aws_route_table" "public" {
  vpc_id = aws_vpc.vpc.id

  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.igw.id
  }

  tags = {
    Name    = "${var.project_name}-${var.project_environment}-public"
    project = var.project_name
    Env     = var.project_environment
  }
}


# Route table creation - Private :  Creating Private Route table for Nat gateway and we are not adding routes here. rote added based on the enable_natgw variable value .[ mentioned above in  [aws_route" "r"] ]


resource "aws_route_table" "private" {
  vpc_id = aws_vpc.vpc.id
   tags = {
    Name    = "${var.project_name}-${var.project_environment}-private"
    project = var.project_name
    Env     = var.project_environment
  }
}


# Route table association - Public : Associating the Public Route table with Public Subnets using count.


resource "aws_route_table_association" "public" {
  count          = 3
  subnet_id      = aws_subnet.public[count.index].id
  route_table_id = aws_route_table.public.id
}


# Route table association - Private :  Associating the Private Route table with Private Subnets using count.



resource "aws_route_table_association" "private" {
  count          = 3
  subnet_id      = aws_subnet.private[count.index].id
  route_table_id = aws_route_table.private.id
}




# Creating Security Group for a Bastion Server. 



resource "aws_security_group" "bastion" {
  name_prefix = "${var.project_name}-${var.project_environment}-bastion-"
  description = "bastion security group"
  vpc_id      = aws_vpc.vpc.id

  ingress {
    from_port        = 22
    to_port          = 22
    protocol         = "tcp"
    cidr_blocks      = ["0.0.0.0/0"]
    ipv6_cidr_blocks = ["::/0"]
  }

  egress {
    from_port        = 0
    to_port          = 0
    protocol         = "-1"
    cidr_blocks      = ["0.0.0.0/0"]
    ipv6_cidr_blocks = ["::/0"]
  }

  tags = {
    Name    = "${var.project_name}-${var.project_environment}-bastion"
    project = var.project_name
    Env     = var.project_environment
  }

  lifecycle {
    create_before_destroy = true
  }
}



# Creating Security Group for a frontend Server. 



resource "aws_security_group" "frontend" {
  name_prefix = "${var.project_name}-${var.project_environment}-frontend-"
  vpc_id      = aws_vpc.vpc.id

  ingress {
    from_port       = 22
    to_port         = 22
    protocol        = "tcp"
    security_groups = [aws_security_group.bastion.id]
  }

  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port        = 0
    to_port          = 0
    protocol         = "-1"
    cidr_blocks      = ["0.0.0.0/0"]
    ipv6_cidr_blocks = ["::/0"]
  }

  tags = {
    Name    = "${var.project_name}-${var.project_environment}-frontend-"
    project = var.project_name
    Env     = var.project_environment
  }

  lifecycle {
    create_before_destroy = true
  }
}


# Creating Security Group for a backend Server. 


resource "aws_security_group" "backend" {
  name_prefix = "${var.project_name}-${var.project_environment}-backend-"
  vpc_id      = aws_vpc.vpc.id

  ingress {
    from_port       = 22
    to_port         = 22
    protocol        = "tcp"
    security_groups = [aws_security_group.bastion.id]
  }

  ingress {
    from_port       = 3306
    to_port         = 3306
    protocol        = "tcp"
    security_groups = [aws_security_group.frontend.id]
  }


  egress {
    from_port        = 0
    to_port          = 0
    protocol         = "-1"
    cidr_blocks      = ["0.0.0.0/0"]
    ipv6_cidr_blocks = ["::/0"]
  }

  tags = {
    Name    = "${var.project_name}-${var.project_environment}-backend-"
    project = var.project_name
    Env     = var.project_environment
  }

  lifecycle {
    create_before_destroy = true
  }
}



# Creating Key Pair for instance creration


resource "aws_key_pair" "mykey" {
  key_name   = "mykey2"
  public_key = file("mykey2.pub")

# Use _SSH-keygen _ command for generating key from your working directory and provide key name as "mykey2".

  tags = {
    Name    = "${var.project_name}-${var.project_environment}-backend-"
    project = var.project_name
    Env     = var.project_environment
  }
}



# AWS bastion Server  creation 


resource "aws_instance" "bastion" {
  ami                    = var.ami-id
  instance_type          = var.instance_type
  key_name               = aws_key_pair.mykey.key_name
  subnet_id              = aws_subnet.public[0].id
  vpc_security_group_ids = [aws_security_group.bastion.id]
  tags = {
    Name    = "${var.project_name}-${var.project_environment}-bastion-"
    project = var.project_name
    Env     = var.project_environment
  }
  lifecycle {
    create_before_destroy = true
  }

}


# AWS frontend Server  creation 

resource "aws_instance" "frontend" {
  ami                         = var.ami-id
  instance_type               = var.instance_type
  key_name                    = aws_key_pair.mykey.key_name
  subnet_id                   = aws_subnet.public[1].id
  vpc_security_group_ids      = [aws_security_group.frontend.id]
  user_data                   = file("wp.sh")
  user_data_replace_on_change = true
  tags = {
    Name    = "${var.project_name}-${var.project_environment}-frontend-"
    project = var.project_name
    Env     = var.project_environment
  }
  lifecycle {
    create_before_destroy = true
  }

}




# AWS backend - Wordpress DB Instance creation 

# mysql1.sh file created udner working directory for DB installation and updates during instance creation time; we have placed  user_data_replace_on_change = true for any changed in suer data will replace the instance with new userdata. I have added the content of "mysql1.sh" at the end of this article.

resource "aws_instance" "backend" {
  ami                         = var.ami-id
  instance_type               = var.instance_type
  key_name                    = aws_key_pair.mykey.key_name
  subnet_id                   = aws_subnet.private[0].id
  vpc_security_group_ids      = [aws_security_group.backend.id]
  user_data                   = file("mysql1.sh")
  user_data_replace_on_change = true
  tags = {
    Name    = "${var.project_name}-${var.project_environment}-backend-"
    project = var.project_name
    Env     = var.project_environment
  }
  lifecycle {
    create_before_destroy = true
  }

}


# Adding a private DNS zone [ It is for automatically get assigned with the private IP of DB instance to a record. say backend.nisichandra.local;  which in turn we can assign directly to  Wp-config file. 

resource "aws_route53_zone" "private" {
  name = var.private_zone_name

  vpc {

    vpc_id = aws_vpc.vpc.id
  }

  tags = {
    Name    = "${var.private_zone_name}"
    project = var.project_name
    Env     = var.project_environment
  }
}



# Adding A record entry in route53 for a private zone ID "nisichandra.local". So that we can internally assign the WordPress DB host value.  backend.nisichandra.local

 resource "aws_route53_record" "private_backend" {
  zone_id = aws_route53_zone.private.zone_id
  name    = "backend"
  type    = "A"
  ttl     = 300
  records = [aws_instance.backend.private_ip]
}
 


# Creating blog.nisichandra.in DNS Entry for public WordPress access.



resource "aws_route53_record" "public_frontend" {
  zone_id = data.aws_route53_zone.selected.id
  name    = "blog"
  type    = "A"
  ttl     = 300
  records = [aws_instance.frontend.public_ip]
}


###  Outputs:


output "bastion-public_ip" {
  value = aws_instance.bastion.public_ip
}
output "frontend-private_ip" {
  value = aws_instance.frontend.private_ip
}
output "backend-private_ip" {
  value = aws_instance.backend.private_ip
}
output "frontend-public_ip" {
  value = aws_instance.frontend.public_ip
}
output "frontend-public_URL" {
  value = aws_route53_record.public_frontend.fqdn
}


# Mysql1.sh file details : 

cat mysql1.sh
# The below code will install mariadb105-server in the backend server. Afetr installtion, the root password will be changed and a Wordpress Databae, Database user and password will be created.

#!/bin/bash

yum install mariadb105-server -y
systemctl restart mariadb.service
systemctl enable mariadb.service
mysql -e "ALTER USER 'root'@'localhost' IDENTIFIED BY 'Pass123';"
mysql -u root -pPass123 -e "CREATE DATABASE wpblog;"
mysql -u root -pPass123 -e "CREATE USER 'wpuser'@'%' IDENTIFIED BY 'wpuser@123';"
mysql -u root -pPass123 -e "GRANT ALL PRIVILEGES ON wpblog.* TO 'wpuser'@'%';"
mysql -u root -pPass123 -e "FLUSH PRIVILEGES;"

 
# WordPress File installation code:
# The below code will install httpd ,php and php-mysqlnd services along with WordPress in the frontend server . Later, the WordPress wp-config file DB connectivity parameter's are setting with proper values.

cat wp.sh

#!/bin/bash
echo "ClientAliveInterval 60" >> /etc/ssh/sshd_config
echo "LANG=en_US.utf-8" >> /etc/environment
echo "LC_ALL=en_US.utf-8" >> /etc/environment
systemctl restart sshd.service

yum install httpd php php-mysqlnd -y
systemctl restart php-fpm.service httpd.service
systemctl enable php-fpm.service httpd.service
wget https://wordpress.org/wordpress-6.0.tar.gz
tar -zxvf wordpress-6.0.tar.gz
rm -rf wordpress-6.0.tar.gz
cd wordpress
cp -r * /var/www/html/
cd /var/www/html/
cp wp-config-sample.php wp-config.php
chown -R apache.apache *
sed -i 's/database_name_here/wpblog/g' wp-config.php
sed -i 's/password_here/wpuser@123/g' wp-config.php
sed -i 's/username_here/wpuser/g' wp-config.php
sed -i 's/localhost/backend.nisichandra.local/g' wp-config.php


![image](https://github.com/Nisi-Chandra/Terraform/assets/134756912/60a252eb-7f4b-4224-8e73-8db61e6a88a7)


Hope the above article will be useful for setting up VPC infra with WordPress installation using Terraform.
Thank you!