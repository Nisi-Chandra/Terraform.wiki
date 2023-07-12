HashiCorp Terraform is an infrastructure as code tool that lets you define both cloud technologies like AWS, Google, Azure and on-prem resources in human-readable configuration files that you can version, reuse, and share. 

How to Install Terraform

Create an IAM user on your AWS console that have access to create the required resources.
Create a dedicated directory where you can create terraform configuration files.
Download Terraform, click here [Terraform](https://www.terraform.io/downloads.html).
Install Terraform, click here [Terraform installation](https://learn.hashicorp.com/tutorials/terraform/install-cli?in=terraform/aws-get-started)
Use the following command to install Terraform

wget https://releases.hashicorp.com/terraform/0.15.3/terraform_0.15.3_linux_amd64.zip

unzip terraform_0.15.3_linux_amd64.zip 

ls -l
-rwxr-xr-x 1 root root 79991413 May  6 18:03 terraform  <<=======

-rw-r--r-- 1 root root 32743141 May  6 18:50 terraform_0.15.3_linux_amd64.zip

mv terraform /usr/bin/

which terraform 

/usr/bin/terraform

The core Terraform workflow Diagram :

![image](https://github.com/Nisi-Chandra/Terraform/assets/134756912/79c1a4b5-8253-4399-9322-2a29a3839382)


Lets create a VPC with WordPress Installation using Terraform Code.


First we can create  provider.tf file  for initializing the provider : 

Note : The terraform files must be created with .tf extension.


 
========

provider "aws" {
  region     = var.region
  access_key = var.access_key
  secret_key = var.secret_key
}
========


Now we can declare the required variables : 


Variables Declaration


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


Now we will see the the datasource declarations : 
===============================================
 
data "aws_route53_zone" "selected" {
  name         = var.public_zone_name
  private_zone = false
}
data "aws_availability_zones" "available" {
  state = "available"
}

 

Main.tf
======
# VPC Creation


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



# Internet gateway Creation


resource "aws_internet_gateway" "igw" {
  vpc_id = aws_vpc.vpc.id

  tags = {
    Name    = "${var.project_name}-${var.project_environment}"
    project = var.project_name
    Env     = var.project_environment
  }
}


# Subnet creation -public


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


# Subnet creation -private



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


# Elastic IP creation

resource "aws_eip" "nat" {
  count  = var.enable_natgw == true ? 1 : 0
  domain = "vpc"
  tags = {
    Name    = "${var.project_name}-${var.project_environment}-Natgw"
    project = var.project_name
    Env     = var.project_environment
  }
}


# NAT Gateway creation




resource "aws_nat_gateway" "nat" {
  count         = var.enable_natgw == true ? 1 : 0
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




resource "aws_route" "r" {
  count = var.enable_natgw == true ? 1 : 0
  route_table_id              = aws_route_table.private.id
 destination_cidr_block = "0.0.0.0/0"
  nat_gateway_id              = aws_nat_gateway.nat[0].id
}

# Route table creation - Public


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



# Route table creation - Private


resource "aws_route_table" "private" {
  vpc_id = aws_vpc.vpc.id

#  route {
#    cidr_block     = "0.0.0.0/0"
#    nat_gateway_id = aws_nat_gateway.nat[0].id
#  }

  tags = {
    Name    = "${var.project_name}-${var.project_environment}-private"
    project = var.project_name
    Env     = var.project_environment
  }
}




# Route table association - Public



resource "aws_route_table_association" "public" {
  count          = 3
  subnet_id      = aws_subnet.public[count.index].id
  route_table_id = aws_route_table.public.id
}


# Route table association - Private



resource "aws_route_table_association" "private" {
  count          = 3
  subnet_id      = aws_subnet.private[count.index].id
  route_table_id = aws_route_table.private.id
}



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


resource "aws_key_pair" "mykey" {
  key_name   = "mykey2"
  public_key = file("mykey2.pub")
  tags = {
    Name    = "${var.project_name}-${var.project_environment}-backend-"
    project = var.project_name
    Env     = var.project_environment
  }
}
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

resource "aws_route53_record" "private_frontend" {
  zone_id = aws_route53_zone.private.zone_id
  name    = "frontend"
  type    = "A"
  ttl     = 300
  records = [aws_instance.frontend.private_ip]
}

resource "aws_route53_record" "private_backend" {
  zone_id = aws_route53_zone.private.zone_id
  name    = "backend"
  type    = "A"
  ttl     = 300
  records = [aws_instance.backend.private_ip]
}

resource "aws_route53_record" "private_bastion" {
  zone_id = aws_route53_zone.private.zone_id
  name    = "bastion"
  type    = "A"
  ttl     = 300
  records = [aws_instance.bastion.private_ip]
}

resource "aws_route53_record" "public_frontend" {
  zone_id = data.aws_route53_zone.selected.id
  name    = "blog"
  type    = "A"
  ttl     = 300
  records = [aws_instance.frontend.public_ip]
}


output "bastion-public_ip" {
  value = aws_instance.bastion.public_ip
}
output "bastion-private_ip" {
  value = aws_instance.bastion.private_ip
}
output "frontend-private_ip" {
  value = aws_instance.frontend.private_ip
}
output "frontend-public_ip" {
  value = aws_instance.frontend.public_ip
}
output "backend-private_ip" {
  value = aws_instance.backend.private_ip
}

