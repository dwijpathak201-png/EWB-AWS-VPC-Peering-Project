# Dwij_Pathak-EWB-AWS-VPC-Peering-Project
AWS VPC Peering — Secure Inter-VPC Communication
Implementation and validation of secure inter-VPC communication using AWS VPC Peering, completed as a practical project for the EWB Courses AWS Architect Associate program.
Project details	
Author	Dwij Pathak
Batch	B2
AWS Region	Sydney (ap-southeast-2)
Availability Zone	ap-southeast-2a
Implementation date	28 November 2026
Status	Infrastructure deployed; private SSH verified; ICMP validation incomplete


Project overview
This project connects two non-overlapping Virtual Private Clouds (VPCs) within the same AWS account and Region using VPC peering. The design aims to enable private communication between two EC2 application instances while restricting administrative access to a public bastion host. Neither application instance is assigned a public IPv4 address.

The infrastructure was configured manually using the AWS Management Console. Windows PowerShell and OpenSSH were used for remote access, while Linux terminal commands were used for connectivity testing. This is a cloud networking implementation, not a conventional application-development project or an automated infrastructure-as-code deployment.
Objectives
- Create two isolated VPCs with non-overlapping IPv4 CIDR blocks.
- Configure public and private subnets, route tables and an Internet Gateway.
- Establish an active VPC peering connection and configure inter-VPC routes.
- Apply least-privilege security group rules.
- Access private EC2 instances through a bastion host using SSH.
- Test network isolation, bidirectional ICMP connectivity and security group rule changes.
- Document troubleshooting, verification results and resource cleanup.
Architecture
```mermaid
flowchart LR
    PC[Windows SSH client] -->|SSH via IGW| Bastion
    subgraph A["VPC A: 10.10.0.0/16"]
        subgraph PUB["Public subnet: 10.10.1.0/24"]
            Bastion["Bastion: 10.10.1.10"]
        end
        subgraph PA["Private subnet: 10.10.2.0/24"]
            AppA["App-A: 10.10.2.10"]
        end
        Bastion -->|SSH| AppA
    end
    subgraph B["VPC B: 10.20.0.0/16"]
        subgraph PB["Private subnet: 10.20.1.0/24"]
            AppB["App-B: 10.20.1.10"]
        end
    end
    Bastion -->|SSH via VPC peering: verified| AppB
    AppA -.-|Intended ICMP via VPC peering| AppB
```
The dotted ICMP path represents the intended communication path, not a successful test. The complete architecture diagram and AWS console screenshots are included in the project report.
Network configuration
Resource	CIDR / private IPv4
ewb-vpc-a	10.10.0.0/16
ewb-vpc-b	10.20.0.0/16
ewb-a-public	10.10.1.0/24
ewb-a-private	10.10.2.0/24
ewb-b-private	10.20.1.0/24
ewb-bastion	10.10.1.10
ewb-app-a	10.10.2.10
ewb-app-b	10.20.1.10


All three EC2 instances used the t3.micro instance type and Amazon Linux 2023. An Internet Gateway was attached only to VPC A. No NAT Gateway was used.
Intended routing configuration
Local VPC routes are implicit in the table below. The final public and App-A private route tables were not fully captured in the evidence archive.
Route table	Destination	Target
ewb-rt-a-public	0.0.0.0/0	Internet Gateway (ewb-igw-a)
ewb-rt-a-public	10.20.0.0/16	VPC peer (ewb-a-b-peer)
ewb-rt-a-private	10.20.0.0/16	VPC peer (ewb-a-b-peer)
ewb-rt-b-private	10.10.0.0/16	VPC peer (ewb-a-b-peer)


Security group configuration
Security group	Inbound traffic	Source
Bastion	SSH (TCP 22)	Authorized client public IPv4 /32
App-A	SSH (TCP 22)	10.10.1.10/32
App-A	ICMPv4 Echo Request	10.20.1.10/32
App-B	SSH (TCP 22)	10.10.1.10/32
App-B	ICMPv4 Echo Request	10.10.2.10/32


Technologies and tools
- Amazon VPC, VPC Peering, EC2, Internet Gateway, Route Tables and Security Groups
- AWS Management Console
- Amazon Linux 2023
- Windows PowerShell and OpenSSH (SSH ProxyJump)
- ICMP connectivity testing (ping)
Repository contents
File	Description
[README.md](README.md)	Project overview, architecture and validation summary
[commands.md](commands.md)	Terminal commands, SSH configuration and testing procedure
[Technical project report (PDF)](Dwij%20Pathak_EWB_VPC_Peering.pdf)	Detailed implementation, resource inventory, screenshots, troubleshooting and cleanup evidence


Implementation and reproduction
1. Create both VPCs and their respective subnets in the same Region.
2. Attach the Internet Gateway to VPC A and associate the custom route tables with their designated subnets.
3. Configure security groups and launch the three EC2 instances with the specified private IPv4 addresses.
4. Configure local SSH access to the bastion and private hosts; perform the pre-peering isolation test.
5. Create and accept the VPC peering connection, then configure the required forward and return routes.
6. Verify private SSH access and perform bidirectional ICMP testing.
7. Attempt the controlled ICMP rule-removal and restoration experiment, record the results and clean up lab resources.
Refer to [commands.md](commands.md) for the command reference and the [technical report](Dwij%20Pathak_EWB_VPC_Peering.pdf) for detailed console configurations and evidence. Reproduction requires an AWS account with appropriate permissions, an EC2 key pair and newly created resources. Historical resource IDs and public IP addresses must not be reused. AWS charges may apply.
Validation results
Test	Observed result	Status
VPC peering connection	Active	Passed
Pre-peering App-A to App-B ICMP	100% packet loss, as expected	Passed
Post-peering App-A to App-B ICMP	100% packet loss	Failed
Reverse App-B to App-A ICMP	100% packet loss	Failed
Local machine to App-B via bastion	SSH session verified	Passed
Private instances without public IPv4	Neither had a public IPv4 address	Passed
Controlled ICMP failure and recovery	Packet loss persisted after attempted restoration	Not demonstrated


The project demonstrated an active peering connection and private administrative SSH access. End-to-end bidirectional ICMP connectivity was not validated. Successful SSH access does not establish successful application-to-application connectivity.
Troubleshooting and limitations
During the implementation, SSH connectivity issues were resolved by correcting the public subnet route-table association and restoring the Internet Gateway default route while adding a separate VPC peering route. The SSH alias resolution issue was resolved by initiating SSH from the local Windows client rather than from inside the bastion shell.

The leading hypothesis for the remaining ICMP failure is a missing or incorrectly associated App-A private peering route. This was not confirmed. Further verification of the App-A route table, security group attachments, outbound rules and network ACLs would be required before repeating the connectivity and controlled recovery tests.
Resource cleanup
The report documents initiation of EC2 termination, empty EBS volume and snapshot dashboards, deletion of the peering connection, and console evidence of security group, subnet, custom route table, Internet Gateway and key pair deletion. Final EC2 termination, deletion of both project VPCs, Elastic IP verification, final billing and local private key deletion were not independently captured. Complete cleanup and absence of charges are therefore not claimed.
Learning outcomes
- IPv4 CIDR planning and public/private subnet design.
- Explicit route-table associations and bidirectional routing requirements.
- Least-privilege security groups and private administrative access through a bastion.
- SSH troubleshooting and network connectivity diagnostics.
- Evidence-based validation of cloud infrastructure and responsible resource cleanup.
Security note
Never commit AWS access keys, passwords, session tokens, private SSH keys (.pem) or other credentials. Use your own authorized resources and current connection details when reproducing this lab.
Reference
EWB Courses — AWS Architect Associate, AWS VPC Peering Student Project workbook, pages 8–14, and the original implementation screenshots documented in the technical project report.
