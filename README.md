<div align="center">

# AWS VPC Peering Project

**Two Amazon VPCs connected with VPC peering, with route tables and security groups configured, tested and cleaned up.**

![AWS](https://img.shields.io/badge/AWS-VPC%20Peering-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)
![Region](https://img.shields.io/badge/Region-ap--southeast--2%20(Sydney)-232F3E?style=for-the-badge)
![EC2](https://img.shields.io/badge/EC2-Amazon%20Linux%202023-FF9900?style=for-the-badge&logo=amazonec2&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed%20%26%20Cleaned%20up-2EA44F?style=for-the-badge)

[Architecture](#architecture) | [Test results](#test-results) | [Evidence gallery](#evidence-gallery) | [Viva Q&A](#viva-questions-and-answers) | [Full report (PDF)](report/Nilesh_EWB_VPC_Peering_December_2026.pdf)

</div>

---

## Table of contents

1. [Project at a glance](#project-at-a-glance)
2. [Objectives](#objectives)
3. [Architecture](#architecture)
4. [Resources](#resources)
5. [Security group rules](#security-group-rules)
6. [How I built it](#how-i-built-it)
7. [Test results](#test-results)
8. [How the traffic flows](#how-the-traffic-flows)
9. [Evidence gallery](#evidence-gallery)
10. [Cleanup](#cleanup)
11. [What I learned](#what-i-learned)
12. [Viva questions and answers](#viva-questions-and-answers)
13. [Repository structure](#repository-structure)

---

## Project at a glance

| | |
|---|---|
| **Student** | Nilesh Indradev Yadav |
| **Organization** | EWB EDUTECH PRIVATE LIMITED |
| **Internship** | AWS With DevOps Internship |
| **Role** | AWS & DevOps Cloud Intern |
| **Batch** | B-2 |
| **Internship start** | 03 November 2026 |
| **Duration** | 30 Days |
| **Mode** | Virtual / Pan India |
| **Project** | AWS VPC Peering |
| **AWS Region** | Asia Pacific (Sydney), `ap-southeast-2` |
| **Completed** | 07 December 2026 |
| **Evidence** | 32 screenshots (S01 to S32) |
| **Report** | [Nilesh_EWB_VPC_Peering_December_2026.pdf](report/Nilesh_EWB_VPC_Peering_December_2026.pdf) |

> [!NOTE]
> All screenshots were captured by me during the lab. Every resource created in this project has been deleted, and no credentials are stored in this repository.

## Objectives

- [x] Build two isolated VPCs with non-overlapping CIDR ranges
- [x] Create a public subnet, private subnets and an internet gateway
- [x] Reach private servers securely through a bastion host
- [x] Connect the two VPCs with a VPC peering connection
- [x] Add routes on both sides of the peering connection
- [x] Restrict access with least-privilege security groups
- [x] Prove connectivity with ping and SSH tests in both directions
- [x] Break and restore connectivity on purpose to understand the cause
- [x] Delete every resource and verify the cleanup

## Architecture

```mermaid
flowchart LR
  Internet((Internet)) --> IGW[ewb-igw-a]
  subgraph VPCA["VPC A: ewb-vpc-a (10.10.0.0/16)"]
    subgraph PUB["Public subnet 10.10.1.0/24"]
      B["ewb-bastion<br/>10.10.1.10"]
    end
    subgraph PRIV["Private subnet 10.10.2.0/24"]
      A["ewb-app-a<br/>10.10.2.10"]
    end
  end
  subgraph VPCB["VPC B: ewb-vpc-b (10.20.0.0/16)"]
    subgraph PRIVB["Private subnet 10.20.1.0/24"]
      C["ewb-app-b<br/>10.20.1.10"]
    end
  end
  IGW --> B
  B -->|SSH| A
  A <-->|"VPC peering: ewb-a-b-peer"| C
```

The administrator connects to the bastion host over the internet (SSH, restricted to one public IP). From the bastion, SSH continues to App-A and App-B, which have no public IP address. The peering connection is the only path between the two VPCs.

## Resources

| Resource | Name | Details |
|---|---|---|
| VPC A | `ewb-vpc-a` | 10.10.0.0/16 |
| VPC B | `ewb-vpc-b` | 10.20.0.0/16 |
| Public subnet A | `ewb-a-public` | 10.10.1.0/24 |
| Private subnet A | `ewb-a-private` | 10.10.2.0/24 |
| Private subnet B | `ewb-b-private` | 10.20.1.0/24 |
| Internet gateway | `ewb-igw-a` | Attached to VPC A |
| Route tables | `ewb-rt-a-public`, `ewb-rt-a-private`, `ewb-rt-b-private` | Peering routes added on both sides |
| Security groups | `ewb-sg-bastion`, `ewb-sg-app-a`, `ewb-sg-app-b` | Least-privilege inbound rules |
| EC2 instances | `ewb-bastion`, `ewb-app-a`, `ewb-app-b` | t3.micro, Amazon Linux 2023, ap-southeast-2a |
| VPC peering | `ewb-a-b-peer` | VPC A (requester) to VPC B (accepter), same account and Region |

<details>
<summary><b>Resource IDs (click to expand)</b></summary>

| Resource | ID |
|---|---|
| ewb-vpc-a | `vpc-0354af2569a7a0c4d` |
| ewb-vpc-b | `vpc-074155091419157ee` |
| ewb-a-public | `subnet-0156a27002dc60a6a` |
| ewb-a-private | `subnet-081c13061dac1d794` |
| ewb-b-private | `subnet-09297ed0169f6b4b9` |
| ewb-igw-a | `igw-0c04629c649e8ce09` |
| ewb-rt-a-public | `rtb-0e26b342c2d200e9d` |
| ewb-rt-a-private | `rtb-06133d3c133637134` |
| ewb-rt-b-private | `rtb-0439df38c9ac97871` |
| ewb-sg-bastion | `sg-04f6ecdfcf5519283` |
| ewb-sg-app-a | `sg-040f9810c9558e924` |
| ewb-sg-app-b | `sg-02f5cc5fbf5abf6b2` |
| ewb-bastion | `i-0d53d25513e2bb45a` |
| ewb-app-a | `i-049a154832ecaca2f` |
| ewb-app-b | `i-095a47e363a067ea4` |
| ewb-a-b-peer | `pcx-0014984103e2ff3d1` |

All of these resources have been deleted.

</details>

## Security group rules

| Security group | Inbound rules |
|---|---|
| `ewb-sg-bastion` | SSH (22) from one administrator public IP (/32) |
| `ewb-sg-app-a` | SSH (22) from `10.10.1.10/32` (bastion); ICMP Echo Request from `10.20.1.10/32` (App-B) |
| `ewb-sg-app-b` | SSH (22) from `10.10.1.10/32` (bastion); ICMP Echo Request from `10.10.2.10/32` (App-A) |

## How I built it

<details>
<summary><b>Step by step (click to expand)</b></summary>

1. **Network:** created `ewb-vpc-a` and `ewb-vpc-b`, the three subnets, the internet gateway and the three route tables, and associated each subnet with its route table (S01 to S06).
2. **Security:** created three security groups with least-privilege inbound rules (S07 to S09).
3. **Compute:** launched the bastion, App-A and App-B instances. Only the bastion has a public IP (S10).
4. **Access:** connected from the laptop to the bastion, then on to App-A with SSH (S11).
5. **Baseline test:** pinged App-B from App-A before peering and confirmed 100% packet loss (S12).
6. **Peering:** created the peering connection from VPC A to VPC B and accepted it (S13).
7. **Routes:** added `10.20.0.0/16` to the VPC A route tables and `10.10.0.0/16` to the VPC B route table (S14 to S19).
8. **Verification:** tested ping in both directions and SSH to App-B through the bastion (S20 to S24).
9. **Controlled failure:** removed one ICMP rule, confirmed the ping failed, restored the rule and confirmed recovery (S25 to S28).
10. **Cleanup:** terminated the instances, deleted the peering connection and every network resource, and verified the result (S29 to S32).

</details>

## Test results

| Test | Run from | Result | Evidence |
|---|---|---|---|
| Ping before peering | App-A to `10.20.1.10` | :x: 100% packet loss | S12 |
| Ping after peering (forward) | App-A to `10.20.1.10` | :white_check_mark: 0% packet loss | S20 |
| Ping after peering (reverse) | App-B to `10.10.2.10` | :white_check_mark: 0% packet loss | S22 |
| SSH to App-B through the bastion | Laptop | :white_check_mark: Login successful | S21 |
| ICMP rule removed from `ewb-sg-app-b` | App-A to `10.20.1.10` | :x: 100% packet loss | S25, S26 |
| ICMP rule restored | App-A to `10.20.1.10` | :white_check_mark: 0% packet loss | S27, S28 |

> [!IMPORTANT]
> An **Active** peering connection does not guarantee connectivity. Removing a single security group rule (S25) broke the ping even though the peering and the routes were correct, and restoring the rule fixed it (S27, S28).

## How the traffic flows

```mermaid
sequenceDiagram
  participant A as ewb-app-a (10.10.2.10)
  participant RA as Route table ewb-rt-a-private
  participant P as Peering ewb-a-b-peer
  participant SB as Security group ewb-sg-app-b
  participant B as ewb-app-b (10.20.1.10)
  A->>RA: ping 10.20.1.10
  RA->>P: route 10.20.0.0/16 to the peering connection
  P->>SB: packet enters VPC B
  SB->>B: ICMP allowed from 10.10.2.10/32
  B-->>P: echo reply, route 10.10.0.0/16 in ewb-rt-b-private
  P-->>A: reply delivered (security groups are stateful)
```

- **Forward path:** `ewb-rt-a-private` has a route for `10.20.0.0/16` to the peering connection, and `ewb-sg-app-b` allows the ICMP request.
- **Return path:** `ewb-rt-b-private` has a route for `10.10.0.0/16` to the peering connection. Security groups are stateful, so the reply is allowed automatically.
- **Not transitive:** VPC B cannot use the internet gateway of VPC A through the peering connection, so VPC B stays private.

## Evidence gallery

Click a section to expand it.

<details>
<summary><b>1. VPCs, subnets and route tables (S01 to S06)</b></summary>

**S01: Public route table, subnet association**
![S01](screenshots/S01-ewb-rt-a-public.png)

**S02: Public route table, routes before peering**
![S02](screenshots/S02-ewb-rt-a-public-routes.png)

**S03: Private route table A, subnet association**
![S03](screenshots/S03-ewb-rt-a-private.png)

**S04: Private route table A, routes before peering**
![S04](screenshots/S04-ewb-rt-a-private-routes.png)

**S05: VPC list**
![S05](screenshots/S05-vpc_s.png)

**S06: Subnet list**
![S06](screenshots/S06-subnets.png)

</details>

<details>
<summary><b>2. Security groups, instances and SSH (S07 to S12)</b></summary>

**S07: Bastion security group, inbound rules**
![S07](screenshots/S07-sg-bastion-inbound.png)

**S08: App-A security group, inbound rules**
![S08](screenshots/S08-sg-app-a-inbound.png)

**S09: App-B security group, inbound rules**
![S09](screenshots/S09-sg-app-b-inbound.png)

**S10: Three instances running**
![S10](screenshots/S10-Instances.png)

**S11: SSH from the laptop to the bastion, then to App-A**
![S11](screenshots/S11-ssh-bastion-to-app-a.png)

**S12: Baseline ping before peering (100% packet loss)**
![S12](screenshots/S12-baseline-ping-fail.png)

</details>

<details>
<summary><b>3. Peering connection and routes (S13 to S19)</b></summary>

**S13: Peering connection Active**
![S13](screenshots/S13-peering-active.png)

**S14: Route to VPC B added in ewb-rt-a-private**
![S14](screenshots/S14-rt-a-private-routes.png)

**S15: ewb-rt-a-private, subnet association**
![S15](screenshots/S15-rt-a-private-association.png)

**S16: Route to VPC A added in ewb-rt-b-private**
![S16](screenshots/S16-rt-b-private-routes.png)

**S17: ewb-rt-b-private, subnet association**
![S17](screenshots/S17-rt-b-private-association.png)

**S18: Route to VPC B added in ewb-rt-a-public**
![S18](screenshots/S18-ewb-rt-a-public-routes.png)

**S19: ewb-rt-a-public, subnet association**
![S19](screenshots/S19-rt-a-public-associations.png)

</details>

<details>
<summary><b>4. Connectivity tests (S20 to S24)</b></summary>

**S20: Forward ping, App-A to App-B (0% packet loss)**
![S20](screenshots/S20-forward-ping-success.png)

**S21: SSH login to App-B through the bastion**
![S21](screenshots/S21-ssh-app-b-login.png)

**S22: Reverse ping, App-B to App-A (0% packet loss)**
![S22](screenshots/S22-reverse-ping-success.png)

**S23: App-A has no public IP**
![S23](screenshots/S23-app-a-no-public-ip.png)

**S24: App-B has no public IP**
![S24](screenshots/S24-app-b-no-public-ip.png)

</details>

<details>
<summary><b>5. Controlled failure and recovery (S25 to S28)</b></summary>

**S25: ICMP rule removed from ewb-sg-app-b**
![S25](screenshots/S25-ewb-sg-app-b-icmp-removed.png)

**S26: Ping fails after the rule was removed (100% packet loss)**
![S26](screenshots/S26-ping-fails-icmp-removed.png)

**S27: ICMP rule restored**
![S27](screenshots/S27-sg-app-b-icmp-restored.png)

**S28: Ping works again (0% packet loss)**
![S28](screenshots/S28-ping-works-again.png)

</details>

<details>
<summary><b>6. Cleanup (S29 to S32)</b></summary>

**S29: All instances terminated**
![S29](screenshots/S29-instances-terminated.png)

**S30: No EBS volumes left**
![S30](screenshots/S30-no-volumes.png)

**S31: Peering connection deleted**
![S31](screenshots/S31-peering-deleted.jpg)

**S32: Only the default VPC remains**
![S32](screenshots/S32-vpc-cleanup.jpg)

</details>

## Cleanup

Everything created for this lab was deleted in dependency order:

- [x] EC2 instances terminated and no EBS volumes left (S29, S30)
- [x] Peering routes removed and the peering connection deleted (S31)
- [x] Security groups, subnets and custom route tables deleted
- [x] Internet gateway detached and deleted
- [x] Both VPCs deleted, only the default VPC remains (S32)
- [x] SSH key pair deleted from AWS and the private key files removed from my laptop

## What I learned

- A subnet is public only when its route table has a route to an internet gateway.
- VPC peering needs non-overlapping CIDR ranges and routes on both sides.
- Security groups are stateful and work per instance. A missing inbound rule blocks traffic even when peering and routes are correct.
- A bastion host gives secure SSH access to servers that have no public IP address.
- Testing before and after every change gives clear proof of cause and effect.
- Deleting resources in dependency order avoids errors and unwanted charges.

## Viva questions and answers

<details>
<summary><b>1. Why is the return route needed?</b></summary>

Traffic must go to App-B and the replies must come back, so both subnets need a route to the other VPC. With only one route, the request would arrive but the reply would be lost.

</details>

<details>
<summary><b>2. Why is the App-B SSH source the bastion private IP?</b></summary>

With ProxyJump, the bastion opens a new SSH connection to App-B. App-B therefore sees `10.10.1.10` (the bastion), not the laptop, as the source.

</details>

<details>
<summary><b>3. Why does an Active peering connection not guarantee ping?</b></summary>

Peering is only the link. Routes on both sides, security group rules and correct IP addresses are also needed. This was proved in S25 and S26: removing one ICMP rule broke the ping while the peering stayed Active.

</details>

<details>
<summary><b>4. Can VPC B use the internet gateway of VPC A over peering?</b></summary>

No. Peering is one-to-one and not transitive, so VPC B cannot use the internet gateway of VPC A and stays private.

</details>

## Repository structure

```
.
├── README.md
├── .gitignore
├── report/
│   └── Nilesh_EWB_VPC_Peering_December_2026.pdf
└── screenshots/
    └── S01 ... S32
```

---

<div align="center">

**Nilesh Indradev Yadav** | AWS With DevOps Internship | Batch B-2

</div>
