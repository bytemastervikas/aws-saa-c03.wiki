## Virtual Private Cloud (VPC)

## Understanding CIDR
1. CIDR stands for - Classless Inter-Domain Routing
2. CIDR provides a range of IP Addresses.
3. Which are used to allocate in Security Groups and AWS Networking in general.
4. A CIDR consists of two components - Base IP and Subnet Mask.
5. Base IP - Represent an IP.
6. Subnet Mask - Define how many bits can change in IP eg. /0 i.e. all 32 bits can change, /8 i.e. remaining 24 bits can change, /32 i.e. no bit can change.
7. Example - 192.168.0.0/24 => 8 bits can change i.e. number of available IPs = 2 power 8 = 256 IPs
8. 192.168.0.0/16 => 16 bits can change i.e. number of available IPs = 2 power 16
9. 192.168.0.0/32 => No bits can change i.e. number of available IPs = only one

## Public Vs Private IP
1. The Internet Assigned Numbers Authority (IANA) reserve certain block of IPv4 addresses to be used as private IP only:
* 10.0.0.0 - 10.255.255.255 (10.0.0.0/8) [to be used in big networks]
* 172.16.0.0 - 172.31.255.255 (172.16.0.0/12) [AWS default VPC are in this range]
* 192.168.0.0 - 192.168.255.255 (192.168.0.0/16) [to be used in home networks]
2. All other IPs available on the internet are Public IPs.

## Default VPC in AWS
1. New EC2 instances are launched by default in the default VPC if not specified.
2. Default VPC has internet connectivity and all EC2 instances inside have public IPv4 addresses.

## VPC in AWS
1. We can have multiple VPCs in an AWS region (max 5 VPCs per region - soft limit)
2. The number of max CIDR per VPC is also 5.
3. Minimum size of a CIDR is /28 i.e. 16 IP addresses.
4. Maximum size of a CIDR is /16 i.e. 65536 IP addresses.
5. VPCs are private so only private IPs are allowed as CIDR.

## VPC Subnet (IPv4)
1. AWS reserves 5 IP addresses (first 4 and last 1) in each subnet.
2. These 5 IP addresses are not available for use and can not be assigned to an EC2 instance.
3. Example: if CIDR block 10.0.0.0/24, then reserved IP addresses are:
* 10.0.0.0 - Network address
* 10.0.0.1
* 10.0.0.2
* 10.0.0.3
* 10.0.0.255 - Network broadcast address

## Internet Gateway
1. Allow resources ex. EC2 instance to connect to the internet.
2. One VPC can only be attached to one Internet Gateway.
3. Internet Gateways on their own do not allow Internet access, route tables must be edited.

## Bastion Hosts
1. Bastion Hosts are EC2 hosted in a public subnet which is used to SSH into our EC2 instances hosted in a private subnet.
2. Bastion Host security group must allow inbound from the internet on port 22 from the public CIDR of your corporation.
3. The security group of the Private EC2 instance must allow the security group of the Bastion Host on port 22.

## NAT Gateway (Network Address Translation Gateway)
1. It is used so that an instance in the private subnet can connect to services outside your VPC but external services can not initiate a connection with those instances. 
2. NATGW is created in a specific availability zone and it uses Elastic IP.
3. It can not be used by EC2 instances in the same subnet (only EC2 instances in other subnets can use it).
4. 5 Gbps of bandwidth with automatic scaling up to 100 Gbps.
5. No security groups to manage.
6. The private subnet is connected to the NAT Gateway which is connected to the Internet Gateway. (Private Subnet => NAT Gateway => Internet Gateway)

## NAT Gateway with High Availability
1. NAT Gateway is resilient within a single availability zone.
2. Must create multiple NAT Gateways in multiple AZs for fault tolerance.
3. There is no cross AZ-failover needed.
4. Because if an AZ goes down it does not need NAT.

## Network Access Control List (NACL)
1. NACL are like a firewall which controls traffic from and to subnets.
2. One NACL per Subnet.
3. Defining the NACL Rules
* Rules have a number, rules with lower number have higher precedence.
* First rule match will drive the decision.
* Example: If we define #100 ALLOW 10.0.0.10/32 and #200 DENY 10.0.0.10/32, the IP address will be allowed because 100 has a higher precedence over 200.
* The last rule is an asterisk (*) and denies a request in case of no rule match.
* AWS recommends adding rules by increment of 100.
4. NACL are a great way of blocking a specific IP address at the subnet level.

## Security Group vs NACL
1. SG: operates at the instance level, NACL: operates at the subnet level
2. SG: supports allow rules only, NACL: supports allow and deny rules
3. SG: Stateful - return traffic is automatically allowed, regardless of any rule, NACL: Stateless - return traffic must be explicitly allowed.
4. SG: All rules are evaluated before deciding to allow traffic, NACL: Rules are evaluated in order.
5. SG: Applies to an EC2 instance when specified, NACL: Automatically applies to all EC2 instances in the subnet to which it is associated.

## VPC Peering
1. Privately connect two VPCs using the AWS network.
2. Must not have overlapping CIDR.
3. VPC Peering connection is not transitive (A--> B, B--> C does not mean A--> C)
4. It is a must to update the route tables in each VPC's subnets to ensure EC2 instances can communicate with each other.
5. We can create a VPC Peering connection between VPCs in different AWS accounts/regions.

## VPC Endpoints (AWS PrivateLink)
1. VPC Endpoints allow us to connect to AWS services using a private network instead of using the public internet..
2. They remove the need for IGW, and NATGW to access AWS services.
3. Types of endpoints - I) Interface Endpoints: support most of the AWS services II) Gateway Endpoints: support S3 and DynamoDB, it is free.

## Scenario - Lambda in VPC accessing DynamoDB
1. Option 1: Access from the public internet
* Lambda is in the Private subnet of VPC, It will require a NAT Gateway in the Public subnet and an Internet Gateway in the Public subnet. In this way, DynamoDB will be accessed using public internet.
2. Option 2: Access using VPC Gateway Endpoint (free and better)
* Deploy a VPC Gateway Endpoint for DynamoDB
* Change the route tables

## VPC Flow Logs
1. Capture information about IP traffic going into our network.
2. Flow logs data into S3 (further can be queried using Athena), CloudWatch and Kinesis Data Firehose.
3. Information contained in the VPC Flow Logs - Source Address and Source Port, Destination Address and Destination Port, Action (Accept/Reject).
4. Architectures to analyse VPC Flow Logs:
* VPC Flow Logs -> CloudWatch Logs -> CloudWatch Contributor Insights -> Top 10 IP Addresses
* VPC Flow Logs -> CloudWatch Logs -> CloudWatch Alarm -> Amazon SNS
* VPC Flow Logs -> S3 Bucket -> Amazon Athena -> Amazon QuickSight

## AWS Site-to-Site VPN
1. Used to create a secure connection between your data centre or branch office and your AWS resources using IP Security (IPSec) tunnels.
2. Virtual Private Gateway (VGW): Created and attached to the VPC from which you want to create the Site-to-Site VPN connection.
3. Customer Gateway (CGW): Software application or physical device on the customer side of the VPN connection.
4. Customer Gateway Device (On-Premise): Which IP address to use?
* It should be a public internet-routable IP address.
* If it has a private IP, it will be behind NAT Gateway so NAT Gateway's public IP address will be used.
5. Important step: enable Route Propagation for the Virtual Private Gateway (VGW) in the route table associated with our subnets.
6. If we try to ping our EC2 instance (hosted in our subnet inside VPC) from on-premise Customer Gateway, we must need to add ICMP protocol in the inbound rules of the security group associated with this EC2 instance.

## AWS VPN Cloud Hub
1. Provide secure communication between multiple sites if you have multiple VPN connections.
2. Low-cost hub and spoke model.
3. To set it up, connect multiple VPN connections on the same VGW.

## Direct Connect (DX)
1. Provides a dedicated private connection from a remote network to your VPC.
2. Direct Connect Gateway: If you want to setup a Direct Connect to one or more VPC in many different regions (of the same account), you must use a Direct Connect Gateway.
3. Connection Types:
* Hosted Connection: 50 Mbps to 10 Gbps
* Dedicated Connection: 1 Gbps to 100 Gbps
4. Lead times are often longer than 1 month to establish a new connection.
5. Direct Connect - Encryption:
* Data in transit is not encrypted but is private.
* AWS DX + VPN = provide encrypted private connection
6. In case Direct Connect fails, you can set up a backup Direct Connect connection (expansive) or a Site-to-Site VPN connection.

## Transit Gateway
1. For having transitive peering between thousands of VPC and on-premises, hub and spoke connection.
2. It is a regional resource but can work across regions.
3. Can also work cross-account.
4. Transit Gateways across regions can also be peered.
5. Support IP Multicast (not supported by any other AWS service)

## VPC Traffic Mirroring
1. Allow you to capture and inspect network traffic in your VPC.
2. Route the traffic to security appliances that you manage (via Network Load Balancer)
3. Use case: content inspection, threat monitoring, troubleshooting etc.

## What is IPv6
1. 3.4 * 10 power 38 unique IP addresses.
2. Every IPv6 address in AWS is public and internet-routable (no private range).

## IPv6 in VPC
1. You can enable IPv6 (these are all public addresses) to operate in dual-stack mode (because IPv4 will always be attached to VPC)
2. So in this case an EC2 instance will get a - Private IPv4 and Public IPv6.
3. They can communicate using either IPv4 or IPv6 to the internet through Internet Gateway.
4. Scenario - If you can not launch an EC2 instance in your subnet
* It is not because it can not acquire and IPv6.
* It's because there are no available IPv4 in your subnet, so create a new IPv4 CIDR in your subnet.

## Egress-only Internet Gateway
1. Used for IPv6 only. (Similar to NAT Gateway but only for IPv6)
2. Allow instances in your VPC to outbound connections over IPv6 but restricting the inbound connections.
3. Rout table updation is required.

## AWS Network Firewall
1. Protect your entire Amazon VPC
2. From layer 3 (Transport Layer) to layer 7 (application layer) protection.




