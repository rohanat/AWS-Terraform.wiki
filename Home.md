# Terraform + AWS CLI Setup Notes (Ubuntu 24.04 WSL)

## **1. Install Terraform**

sudo apt update
sudo apt install -y gnupg software-properties-common curl wget

**Add HashiCorp GPG key**

wget -O- https://apt.releases.hashicorp.com/gpg | \
gpg --dearmor | \
sudo tee /usr/share/keyrings/hashicorp-archive-keyring.gpg > /dev/null

**Add HashiCorp repository**

echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] \
https://apt.releases.hashicorp.com $(. /etc/os-release && echo $VERSION_CODENAME) main" | \
sudo tee /etc/apt/sources.list.d/hashicorp.list

**Verify installation**

terraform version

## **2. Configure AWS CLI Profile**

aws configure --profile dev

**View profiles**

aws configure list-profiles

**Test credentials**

aws sts get-caller-identity --profile dev

**Set profile for current session**

export AWS_PROFILE=dev

**Make profile permanent**

echo 'export AWS_PROFILE=dev' >> ~/.bashrc
source ~/.bashrc

## 3. Create a Terraform Test Project

mkdir terraform-test
cd terraform-test

Create main.tf

terraform {
  required_version = ">= 1.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}

provider "aws" {
  region = "ap-southeast-1"
}

resource "aws_s3_bucket" "test_bucket" {
  bucket = "your-unique-bucket-name"

  tags = {
    Name        = "Terraform Test"
    Environment = "Dev"
  }
}

## 4. Terraform Workflow

terraform init
terraform validate
terraform plan
terraform apply

Check Terraform State
terraform state list

Clean Up Resources

terraform destroy
