# AWS Solutions Architect Labs

![Terraform CI](https://github.com/DavidG0m3z/aws-solutions-architect-labs/actions/workflows/terraform-ci.yml/badge.svg)
![Terraform](https://img.shields.io/badge/Terraform-IaC-7B42BC?logo=terraform&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-Cloud-FF9900?logo=amazonwebservices&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)

A collection of AWS architectures designed and implemented with Terraform.
Each lab solves a real business scenario with a focus on high availability, security, performance and cost.

## About

Each lab starts with a business problem, for example: *"An insurance company wants to reduce database operations and improve availability."*
I analyze the requirements, design an architecture on AWS, and implement it as code with Terraform.

Every lab includes:

- **The scenario** and its key requirements
- **An architecture diagram**
- **Design decisions** and the trade-offs behind them
- **Terraform code** that you can deploy and destroy
- **A cost estimate**
- **Notes for the AWS Certified Solutions Architect – Associate (SAA-C03) exam**

Scenarios are based on AWS SimuLearn: Solutions Architect.
All Terraform implementations and documentation are my own.

## Labs

| # | Lab | AWS services | Well-Architected pillar | Status |
|---|---|---|---|---|
| 01 | [Databases in Practice](./01-databases-in-practice/) | RDS, Multi-AZ, Read Replica | Reliability | 🚧 |

✅ Done · 🚧 In progress

## Skills demonstrated

- **Infrastructure as Code** with Terraform
- **High availability** and fault tolerance across Availability Zones
- **Networking**: VPC, subnets, security groups
- **Security**: least privilege and secrets management
- **Cost awareness**: right-sizing and clean-up of resources
- **CI**: automatic format and validation checks with GitHub Actions

## Repository structure

```
aws-solutions-architect-labs/
├── .github/workflows/      # CI pipeline (terraform fmt + validate)
├── docs/                   # Lab template and shared documentation
└── 01-databases-in-practice/
    ├── README.md           # Scenario, diagram, decisions, costs
    ├── main.tf
    ├── variables.tf
    └── outputs.tf
```

Each lab is independent and has its own Terraform state.

## How to use

### Prerequisites

- [Terraform](https://developer.hashicorp.com/terraform/install) 1.15 or later
- [AWS CLI](https://aws.amazon.com/cli/) configured with your credentials
- An AWS account

### Deploy a lab

```bash
cd 01-databases-in-practice
terraform init
terraform plan
terraform apply
```

### Destroy a lab

```bash
terraform destroy
```

> ⚠️ **Cost warning:** these labs create real AWS resources that cost money.
> Always run `terraform destroy` when you finish testing.
> Labs use small instance types to keep costs low.

## Author

**David Ardila Gómez** — Backend developer focused on cloud and DevOps

- GitHub: [@DavidG0m3z](https://github.com/DavidG0m3z)
- LinkedIn: [d4vidg0mez](https://www.linkedin.com/in/d4vidg0mez)
- Blog: [deividDev](https://YOUR-SUBSTACK-URL)

## License

This project is licensed under the [MIT License](./LICENSE).