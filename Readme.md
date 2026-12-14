
# AWS VPC Public and Private Subnet Using NAT Gateway

## 1. Project Overview
This project demonstrates how to create a VPC with public and private subnets and provide internet access to a private Windows EC2 instance using a NAT Gateway.

## 2. AWS Services Used
- Amazon VPC
- Amazon EC2
- Internet Gateway (IGW)
- NAT Gateway
- Route Tables
- Security Groups

## 3. Project Objectives
- Create a custom VPC.
- Create public and private subnets.
- Configure an Internet Gateway.
- Configure public and private route tables.
- Create a NAT Gateway with an Elastic IP.
- Launch Windows EC2 instances in public and private subnets.
- Connect to the private Windows EC2 instance through the public EC2 instance using RDP.
- Verify internet connectivity from the private EC2 instance.

## 4. Network Configuration

VPC CIDR: 20.0.0.0/16

Public Subnet CIDR: 20.0.1.0/24

Private Subnet CIDR: 20.0.2.0/24

## 5. Implementation Steps
1. Created a custom VPC.
2. Created public and private subnets.
3. Attached an Internet Gateway to the VPC.
4. Created and configured the public route table.
5. Created and configured the private route table.
6. Created a NAT Gateway in the public subnet and assigned an Elastic IP.
7. Launched a Windows EC2 instance in the public subnet.
8. Launched another Windows EC2 instance in the private subnet without a public IP.
9. Connected to the public EC2 instance using Remote Desktop (RDP).
10. Connected from the public EC2 instance to the private EC2 instance using its private IP address.
11. Tested internet connectivity from the private EC2 instance.

## 6. Network Routing
- Public Route Table: Internet traffic routed through the Internet Gateway.
- Private Route Table: Outbound internet traffic routed through the NAT Gateway.
- Local Route: Allows communication within the VPC.

## 7. Project Results
- Successfully created public and private subnets.
- Successfully connected to the private Windows EC2 instance through the public EC2 instance.
- Verified outbound internet connectivity from the private EC2 instance through the NAT Gateway.
- Private EC2 instance does not have a public IP address.

## 8. Screenshots
Refer to the screenshots folder for VPC configuration, subnet creation, route tables, NAT Gateway, EC2 instances, RDP connection, and connectivity testing.

## 9. Conclusion
Successfully implemented AWS VPC networking with public and private subnets. Configured secure access to a private Windows EC2 instance through a public EC2 instance and provided outbound internet connectivity using a NAT Gateway.
