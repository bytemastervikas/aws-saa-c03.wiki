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

