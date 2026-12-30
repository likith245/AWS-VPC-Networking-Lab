# AWS-VPC-Networking-Lab
Hands-on AWS networking lab implementing custom VPC, public and private subnets, route tables, Internet Gateway, security groups, Network ACLs and secure SSH access through a bastion host.
# AWS VPC Networking & Secure Infrastructure Lab

## Project Overview

This project demonstrates the design and implementation of a secure AWS Virtual Private Cloud (VPC) using the KodeKloud AWS Playground. The infrastructure includes public and private subnets, Linux EC2 instances, route tables, an Internet Gateway and network security controls.

## Project Objectives

- Design and configure a custom AWS VPC.
- Implement public and private network segmentation.
- Configure routing and internet connectivity.
- Implement security groups and Network ACLs.
- Establish secure SSH access through a bastion host.
- Validate network connectivity and isolation.
- Troubleshoot AWS networking issues.

## Technologies Used

- Amazon Web Services (AWS)
- Amazon VPC
- Amazon EC2
- Amazon Linux
- Internet Gateway
- Route Tables
- Security Groups
- Network ACLs
- SSH ProxyJump
- Windows PowerShell
- KodeKloud AWS Playground

## Network Architecture

| Component | Configuration |
|---|---|
| Region | us-east-1 |
| VPC | 10.0.0.0/16 |
| Public Subnet | 10.0.1.0/24 |
| Private Subnet | 10.0.2.0/24 |
| Public EC2 | Bastion Host |
| Private EC2 | Internal Linux Server |
| Internet Gateway | Public Internet Access |
| NAT Gateway | Not configured |

## Implementation

1. Created a custom VPC.
2. Configured public and private subnets.
3. Created and attached an Internet Gateway.
4. Configured public and private route tables.
5. Implemented security groups.
6. Deployed Linux EC2 instances.
7. Configured SSH access through a bastion host.
8. Configured subnet-level network security.
9. Performed connectivity testing and troubleshooting.

## Troubleshooting

The project involved investigating and resolving networking and SSH configuration issues, including:

- Internet Gateway and VPC association errors.
- Invalid Internet Gateway resource IDs.
- Direct SSH connectivity timeouts to private EC2 instances.
- SSH private key file path issues.
- SSH client configuration and ProxyJump errors.

## Skills Demonstrated

- AWS Cloud Networking
- Linux System Administration
- TCP/IP and CIDR Subnetting
- Network Segmentation
- Routing and Firewall Configuration
- Secure Remote Administration
- Infrastructure Troubleshooting
- Technical Documentation

## Project Documentation

Detailed implementation procedures, configuration screenshots and connectivity testing are available in the project documentation PDF.

## Conclusion

This project provided hands-on experience in AWS cloud networking, secure infrastructure deployment, network isolation and Linux server administration. It demonstrates the practical application of cloud networking and infrastructure security concepts.

## Author

Likith Umesh

Master of Information and Communication Technology | IT Infrastructure & Systems Administration
