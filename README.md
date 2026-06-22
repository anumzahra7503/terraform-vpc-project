# AWS VPC Infrastructure with Terraform

Production-ready AWS VPC infrastructure provisioned using Terraform.

## Overview

This project provides reusable Terraform configurations for creating and managing AWS networking resources. It follows Infrastructure as Code (IaC) best practices and supports highly available and scalable environments.

## Features

* Multi-AZ VPC deployment
* Public and private subnets
* Internet Gateway
* NAT Gateways
* Route Tables
* Elastic IPs
* IPv4 and IPv6 support
* DNS Hostnames and DNS Resolution
* Tagging support
* Modular and reusable design

## Technology Stack

* Terraform
* AWS VPC
* EC2
* Route Tables
* Internet Gateway
* NAT Gateway

## Prerequisites

* Terraform >= 1.0
* AWS CLI
* Configured AWS credentials

## Usage

Initialize Terraform:

```bash
terraform init
```

Review the execution plan:

```bash
terraform plan
```

Deploy the infrastructure:

```bash
terraform apply
```

Destroy the infrastructure:

```bash
terraform destroy
```

## Project Structure

```
examples/
modules/
main.tf
variables.tf
outputs.tf
versions.tf
```

## Use Cases

* Kubernetes clusters
* Production workloads
* Multi-tier applications
* High availability architectures
* Secure network segmentation

## Future Enhancements

* EKS integration
* Transit Gateway support
* VPC Peering
* CI/CD pipelines with GitHub Actions
* Automated security scanning

## Author

**Anum Zahra**

Senior DevOps Engineer

GitHub: https://github.com/anumzahra7503

## License

This project is distributed under the Apache 2.0 License.
# terraform-vpc-project
# terraform-vpc-project
# terraform-vpc-project
