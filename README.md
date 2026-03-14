# AWS Multi-Tier VPC

A multi-tier AWS VPC built from scratch with public and private subnets, Internet Gateway, route tables, and a bastion host for secure SSH access to private instances.

## Architecture

![VPC Architecture](architecture/architecture.png)

## Infrastructure Summary

| Resource | Name | Value |
|---|---|---|
| VPC | Production | 10.0.0.0/16 |
| Region / AZ | — | eu-north-1a |
| Public subnet | public-subnet | 10.0.1.0/24 |
| Private subnet (app) | private-app-subnet | 10.0.2.0/24 |
| Private subnet (db) | private-db-subnet | 10.0.3.0/24 |
| Internet Gateway | prod-igw | attached to VPC |
| Public route table | prod-rt-public | 0.0.0.0/0 → prod-igw |
| Private route table | prod-rt-private | 10.0.0.0/16 → local only |
| Bastion security group | bastion-sg | port 22 inbound from my IP |

## What Was Built

**VPC** — A custom VPC named Production with CIDR `10.0.0.0/16`, replacing the default VPC. DNS resolution enabled, DNS hostnames disabled (not needed for this project).

**Subnets** — Three subnets in `eu-north-1a`. The public subnet hosts the bastion host and has a route to the internet. The two private subnets (app tier and DB tier) have no internet route — they are fully isolated except for internal VPC traffic.

**Internet Gateway** — `prod-igw` is attached to the VPC and referenced in the public route table. Only the public subnet can reach the internet through it.

**Route Tables** — Two route tables. `prod-rt-public` has two routes: local (`10.0.0.0/16`) and internet (`0.0.0.0/0 → prod-igw`). `prod-rt-private` is shared by both private subnets and has only the local route — no outbound internet path.

**Bastion Host** — An EC2 instance in the public subnet acting as a jump box. It is the only entry point into the private network. The `bastion-sg` security group allows SSH (port 22) inbound from my IP only (`/32`). Private instances allow SSH only from the bastion security group, not from the internet.

## Network Access Flow

```
Your machine
    │
    │  SSH port 22
    ▼
Bastion Host (public-subnet, public IP)
    │
    │  SSH hop (private IP)
    ▼
App EC2 (private-app-subnet) ◄──── VPC local ────► DB EC2 (private-db-subnet)
```

Private instances have no public IP and no internet route. The only way in is through the bastion.

## Design Decisions

**No NAT Gateway** — Private instances cannot initiate outbound internet connections. This is intentional for this project to avoid running costs (~$0.045/hr). In production, a NAT Gateway in the public subnet would allow private instances to pull package updates without being publicly reachable.

**Shared private route table** — Both private subnets share `prod-rt-private`. This works here because both subnets have the same routing requirements (local only). In a more complex setup, each tier would get its own route table for finer control.

**Single AZ** — All three subnets are in `eu-north-1a`. A production deployment would spread subnets across at least two AZs for high availability. Kept to one AZ here to keep the scope focused.

**Bastion as sole entry point** — No application EC2 is directly internet-facing. All SSH access goes through the bastion, which is restricted to a single IP. This mirrors the security posture of real production environments.

## How to Replicate

1. Create a VPC with CIDR `10.0.0.0/16`
2. Create three subnets — one public (`10.0.1.0/24`), two private (`10.0.2.0/24`, `10.0.3.0/24`)
3. Create and attach an Internet Gateway to the VPC
4. Create a public route table — add route `0.0.0.0/0 → IGW`, associate with public subnet
5. Create a private route table — local route only, associate with both private subnets
6. Create `bastion-sg` — allow inbound SSH (port 22) from your IP only
7. Create `private-sg` — allow inbound SSH (port 22) from `bastion-sg` only
8. Launch a `t2.micro` EC2 in the public subnet with auto-assign public IP enabled — this is the bastion
9. Launch EC2s in each private subnet (no public IP)
10. SSH into bastion, then hop into private instances using their private IPs

## Screenshots

| Resource | Screenshot |
|---|---|
| VPC | ![VPC](screenshots/01-vpc.png) |
| Subnets | ![Subnets](screenshots/02-subnets.png) |
| Resource map | ![Resource Map](screenshots/03-resource-map.png) |
| Security groups | ![Security Groups](screenshots/04-security-groups.png) |
| Route tables | ![Route Tables](screenshots/05-route-tables.png) |

## Services Used

`AWS VPC` · `EC2` · `Internet Gateway` · `Route Tables` · `Security Groups`
