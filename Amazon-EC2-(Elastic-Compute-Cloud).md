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
1. On-Demand Instances
* Pay for what you use.
* Has the highest cost but no upfront payment. 
* Recommended for short-term and uninterrupted workloads.

2. Reserved
* Upto 72% discount compared to On-Demand
* Recommended for long-term and steady usage applications
* Reservation period - 1 year and 3 years
* Reserved instance's scope - regional or zonal
* No upfront, partial upfront and All upfront - all three options are available

3. Saving Plans (1 & 3 years): 
* Commitment to an amount of usage, long workload
* Usage beyond EC2 Saving Plan is billed at the On-Demand price
* Locked to a specific instance family & AWS region eg. M5 in us-east-1

4. Spot Instances: short workload, cheap but can lose instances so less reliable

5. Dedicated Hosts 
* Book an entire physical server
* Allow you to address compliance requirements and use your existing server bound software licenses.
* The most expansive option.
* Useful for software that have complicated licensing model (BOYL - Bring Your Own License)

6. Dedicated Instances: no other customer will share your hardware
7. Capacity Reservations: reserve capacity in specific AZ for any duration

Q. AWS Dedicated Host vs Dedicated Instance why is the first more expensive than the later?

Ans: Your instance runs on some dedicated hardware. Its not lockdown to you. If you stop/start instance, you can get some other hardware somewhere else. Basically, the hardware is "yours" (you are not sharing it with others) for the time your instance is running. You stop/start it, you may get different physical machine later on (maybe older, maybe newer, maybe its specs will be a bit different), and so on. So your instance is moved around on different physical servers - whichever is not occupied by others at the time.

With Dedicated Host the physical server is basically yours. It does not change, it's always the same physical machine for as long as you are paying.


## EC2 Instance Placement Strategy (Placement Groups)
1. Cluster: Same AZ
* Cluster of EC2 Instances in the same availability group.
* Pros - 10 Gbps bandwidth between instances => very low latency
* Use cases - Big data job that needs to be completed fast, applications that need extremely low latency and high network throughput

2. Spread: Multi AZ
* EC2 Instances span accross multiple AZs.
* Pros - Reduced risk of simultaneous failure.
* Cons - Limited to 7 instances per AZ
* Use cases - Applications that need to maximize high availability, critical applications where each instance must be isolated from failure from each other.

3. Partition: Racks
* Spread instances across logical partitions.
* Instances in one partition do not share the underlying hardware with the other partition.
* EC2 Instance get partition information as metadata.
* Pros - A partition failure can affect many EC2 but won't affect other partitions.
* Use cases - Cassandra, Kafka, Hbase.


