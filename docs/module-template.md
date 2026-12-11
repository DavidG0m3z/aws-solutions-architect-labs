# 01 – Databases in Practice

## Scenario
An insurance company wants to [goal].
Currently, [problem].

## Requirements
| Requirement | AWS service | Why |
|---|---|---|
| High availability | RDS Multi-AZ | Automatic failover to a standby in another AZ |

## Architecture
[Mermaid diagram]

## Design decisions
- I chose **X** over **Y** because ...
- **X** provides ..., while **Y** is used for ...

## Differences from the lab
- The lab uses `db.t3.xlarge`. This implementation uses `db.t3.micro` to reduce cost.

## Estimated cost
Approximately $X per hour. Run `terraform destroy` after testing.

## How to deploy
terraform init
terraform plan
terraform apply

## SAA-C03 notes
- Keywords: "high availability" → Multi-AZ
- Common trap: ...