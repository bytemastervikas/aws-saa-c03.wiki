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
