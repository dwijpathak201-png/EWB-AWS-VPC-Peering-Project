# AWS VPC Peering — Command Reference

**Project:** Implementation and Validation of Secure Inter-VPC Communication Using AWS VPC Peering  
**Program:** EWB Courses — AWS Architect Associate  
**Lab date:** 28 November 2026  
**AWS Region:** Sydney (`ap-southeast-2`)

This file documents the terminal commands used in the lab and the corresponding verification procedure. VPCs, subnets, route tables, security groups, EC2 instances and VPC peering were configured through the AWS Management Console, not through an infrastructure-as-code deployment. The commands below are organized by execution environment and are not a standalone provisioning script.

## 1. Lab addressing

| Host | Address | SSH alias |
| --- | --- | --- |
| Bastion | Public IPv4 assigned during the lab | `ewb-bastion` |
| App-A | `10.10.2.10` | `ewb-app-a` |
| App-B | `10.20.1.10` | `ewb-app-b` |

- VPC-A CIDR: `10.10.0.0/16`
- VPC-B CIDR: `10.20.0.0/16`
- EC2 operating system: Amazon Linux 2023
- SSH user: `ec2-user`
- SSH key pair: `ewb-lab`

## 2. Prepare SSH on the local Windows machine

**Environment:** Windows PowerShell.

Check that the OpenSSH client is available:

```powershell
ssh -V
```

Create the local SSH directory and copy the downloaded EC2 key into it:

```powershell
New-Item -ItemType Directory -Force "$HOME\.ssh"
Copy-Item "$HOME\Downloads\ewb-lab.pem" "$HOME\.ssh\ewb-lab.pem"
```

Restrict the private key's permissions:

```powershell
$key = "$HOME\.ssh\ewb-lab.pem"
$account = whoami
icacls $key /grant:r "${account}:(R)"
icacls $key /inheritance:r
```

The private key remains on the local machine and must not be committed to GitHub.

## 3. SSH client configuration

The following configuration records the SSH aliases and jump-host arrangement used in the final project report. Store it in the local OpenSSH configuration file (`%USERPROFILE%\.ssh\config`). Replace `<BASTION_PUBLIC_IPV4>` with the currently assigned public IPv4 address if reproducing the lab.

```sshconfig
Host ewb-bastion
    HostName <BASTION_PUBLIC_IPV4>
    User ec2-user
    IdentityFile ~/.ssh/ewb-lab.pem
    IdentitiesOnly yes

Host ewb-app-a
    HostName 10.10.2.10
    User ec2-user
    IdentityFile ~/.ssh/ewb-lab.pem
    IdentitiesOnly yes
    ProxyJump ewb-bastion

Host ewb-app-b
    HostName 10.20.1.10
    User ec2-user
    IdentityFile ~/.ssh/ewb-lab.pem
    IdentitiesOnly yes
    ProxyJump ewb-bastion
```

The bastion provides the administrative entry point. The application instances do not require public IPv4 addresses. SSH aliases are invoked from the local Windows machine, not from inside the bastion shell.

## 4. Establish SSH connectivity

**Environment:** Local Windows PowerShell.

Connect to the bastion:

```powershell
ssh ewb-bastion
```

Inside the remote Linux session, inspect the host identity:

```bash
hostname
hostname -I
whoami
```

Return to the local terminal:

```bash
exit
```

Connect to App-A through the bastion:

```powershell
ssh ewb-app-a
```

Inside App-A, verify the host identity and private address:

```bash
hostname
hostname -I
whoami
```

## 5. Baseline connectivity before VPC peering

**Environment:** App-A Linux shell.

```bash
ping -c 4 10.20.1.10
```

- Expected: no inter-VPC ICMP connectivity before peering and associated routing.
- Observed: 4 packets transmitted, 0 received; 100% packet loss.
- Status: baseline test passed.

## 6. Configure VPC peering and routing

**Environment:** AWS Management Console.

The peering connection and routes were managed through the console. The intended remote-network routes were:

| Route-table side | Destination | Target |
| --- | --- | --- |
| VPC-A application subnet | `10.20.0.0/16` | VPC peering connection |
| VPC-A bastion subnet | `10.20.0.0/16` | VPC peering connection |
| VPC-B application subnet | `10.10.0.0/16` | VPC peering connection |

The bastion public subnet also requires its internet gateway route for public SSH access. Security groups and route-table associations must permit the intended traffic. Refer to the project PDF for configuration screenshots and the actual resource inventory.

## 7. Post-peering forward connectivity test

**Environment:** App-A Linux shell.

```bash
ping -c 4 10.20.1.10
```

- Expected: successful replies from App-B (0% packet loss).
- Observed: 4 packets transmitted, 0 received; 100% packet loss.
- Status: positive ICMP test failed.

Return to the local terminal before opening another SSH session:

```bash
exit
```

## 8. Private SSH connectivity to App-B

**Environment:** Local Windows PowerShell.

```powershell
ssh ewb-app-b
```

Inside the remote App-B Linux shell:

```bash
hostname
hostname -I
whoami
```

- Expected: an authenticated shell on App-B via the bastion.
- Observed: an `ec2-user` session on private address `10.20.1.10`.
- Status: private SSH test passed.

## 9. Reverse inter-VPC connectivity test

**Environment:** App-B Linux shell.

```bash
ping -c 4 10.10.2.10
```

- Expected: successful replies from App-A (0% packet loss).
- Observed: 4 packets transmitted, 0 received; 100% packet loss.
- Status: reverse ICMP test failed.

## 10. Controlled ICMP failure and recovery procedure

The workbook's intended experiment is to remove only the App-B inbound ICMP Echo Request rule from `10.10.2.10/32`, preserve the SSH rule, repeat the forward ping from App-A, restore the exact ICMP rule, and run the ping again.

Return to the local terminal if still connected to App-B, then reconnect to App-A:

```powershell
ssh ewb-app-a
```

**App-A Linux shell — rule-removal phase:**

```bash
ping -c 4 10.20.1.10
```

**App-A Linux shell — attempted restoration phase:**

```bash
ping -c 4 10.20.1.10
```

| Stage | Expected packet loss | Observed packet loss |
| --- | --- | --- |
| Before removal (post-peering) | 0% | 100% |
| Rule-removal phase | 100% | 100% |
| Restoration phase | 0% | 100% |

The positive ICMP baseline was already failing. The captured tests therefore do not demonstrate an isolated security-group-induced failure or successful recovery. The report also does not contain independent screenshots confirming the exact rule-removal and restoration states.

## 11. Session termination and resource cleanup

Terminate the remote shell:

```bash
exit
```

AWS resource cleanup was performed using the AWS Management Console. Documented cleanup includes three security groups, three project subnets, three custom route tables, the internet gateway and the EC2 key pair. Refer to the report for supporting screenshots. Deletion of both VPCs, Elastic IP verification, final billing checks and deletion of the local private key were not independently captured in the report; they must not be treated as verified by this file.

## 12. Verification summary

| Test | Result |
| --- | --- |
| Pre-peering isolation | Passed |
| Post-peering App-A to App-B ICMP | Failed |
| App-B to App-A ICMP | Failed |
| Laptop to private App-B via bastion SSH | Passed |
| Application instances without public IPv4 addresses | Passed |
| Controlled ICMP recovery | Not demonstrated |

The lab demonstrated VPC peering configuration and private administrative SSH access. End-to-end bidirectional ICMP connectivity was not validated. SSH success does not establish that the ICMP acceptance criteria were met.

## References and repository safety

- EWB AWS VPC Peering Student Project workbook.
- Final AWS VPC Peering technical project report and implementation screenshots included with this submission.
- No private SSH keys, passwords, AWS access keys or live public host addresses are included in this command reference.
