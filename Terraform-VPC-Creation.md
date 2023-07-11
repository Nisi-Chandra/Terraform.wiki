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

 


