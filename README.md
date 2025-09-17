# Terraform — Secure VPC with Public & Private EC2

This Terraform configuration deploys a minimal **hub-and-spoke style VPC** with a **public-facing EC2** instance and a **private EC2** instance that is not directly reachable from the internet.

### Architecture

```
VPC (CIDR: <var.vpc_cidr>)
├── Public Subnet (AZa)
│   ├─ Internet Gateway (igw)
│   ├─ Route Table: 0.0.0.0/0 -> igw
│   └─ EC2 (public)  [public IP]
│
└── Private Subnet (AZa)
    ├─ Route Table: local only {no NAT}
    └─ EC2 (private) [no public IP]
```

- **No NAT Gateway** is created (by design). Private instance has no egress to the internet unless you add NAT.

### What it creates
- **VPC** with IPv4 CIDR, DNS support/name tags
- **Public subnet** + **Private subnet**
- **Internet Gateway** and **public route table/association**
- **EC2 instances**: one public, one private (private has no internet egress)
- **Security Groups** for inbound access (e.g., RDP/SSH)
- **Key pairs** for instances

### Variables
- `vpc_id`
- `vpc_cidr_block`
- `subnet_cidr_block-pub`
- `subnet_cidr_block-priv`
- `availability_zone-pub`
- `availability_zone-priv`
- `rt_route`
- `key_pair_names`
- `public_ec2_ami`
- `private_ec2_ami`
- `public_instance_type`
- `private_instance_type`
- `pub_ec2_instance_name`
- `priv_ec2_instance_name`
- `route_table_tag_name`
- `internet_gateway_tag_name`
- `subnet_tag_name-pub`
- `subnet_tag_name-priv`

## Prerequisites
- Terraform installed
- An AWS account + credentials (env vars, shared credentials file, or SSO)
- IAM permissions for VPC, EC2, networking

## Quick start
```bash
terraform init
terraform validate
terraform plan -out tf.plan
terraform apply tf.plan
```

## Configure
Update values in **`variables.tf`** and `main.tf` as needed:
- VPC & subnet CIDRs, tags
- Instance AMIs/types/user-data
- Ingress CIDR(s) for Security Groups (restrict to your IP)
- Key pair names

## Outputs (typical)
- Public instance ID and public IP
- Private instance ID and private IP
- Security group IDs
- VPC/Subnet IDs

## Security Notes
- Do **not** commit `.pem` files to version control.
- Restrict Security Group ingress to your IP/CIDR (avoid `0.0.0.0/0`).
- If you need private instance internet access, add a **NAT Gateway** and route `0.0.0.0/0 -> NAT`.
- Prefer **SSM Session Manager** over direct SSH/RDP where possible.

## Destroy
```bash
terraform destroy
```

---
_This updated README supersedes the earlier bullet list for clarity and day-2 ops._
