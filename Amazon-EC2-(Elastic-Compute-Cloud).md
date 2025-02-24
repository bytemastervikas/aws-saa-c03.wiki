# EC2 (Elastic Compute Cloud)

## EC2 sizing and configuration options
1. Network attached storage - EBS and EFS
2. Hardware storage - EC2 Instance Store
3. Firewall rules - security group
4. Bootstrap script (configure at the first launch) - EC2 User Data
* The EC2 User Data script runs with root user only.

## EC2 Instance - Naming convention
* example: m5.2xlarge, m = instance class, 5 = generation, 2xlarge = size within the instance class

## EC2 Instance - Types
1. General Purpose
* Balance between - Compute, Memory and Networking. Example: t2.micro
2. Compute Optimized
3. Memory Optimized
4. Storage Optimized

## Introduction to Security Groups
1. Security groups are fundamental to network security in AWS.
2. Security groups only contain allow rules.
3. Security groups rules can be referenced by IP or by another security group.
4. All inbound traffic is blocked by default.
5. All outbound traffic is authorised by default.

## EC2 Instances Purchasing Options
1. On-Demand Instances: short workload
2. Reserved: long workload
3. Saving Plans (1 & 3 years): commitment to an amount of usage, long workload
4. Spot Instances: short workload, cheap but can loose instances so less reliable
5. Dedicated Hosts: book an entire physical server
6. Dedicated Instances: no other customer will share your hardware
7. Capacity Reservations: reserve capacity in specific AZ for any duration

Q. AWS Dedicated Host vs Dedicated Instance why is the first more expensive than the later?

Ans: Your instance runs on some dedicated hardware. Its not lockdown to you. If you stop/start instance, you can get some other hardware somewhere else. Basically, the hardware is "yours" (you are not sharing it with others) for the time your instance is running. You stop/start it, you may get different physical machine later on (maybe older, maybe newer, maybe its specs will be a bit different), and so on. So your instance is moved around on different physical servers - whichever is not occupied by others at the time.

With Dedicated Host the physical server is basically yours. It does not change, it's always the same physical machine for as long as you are paying.


