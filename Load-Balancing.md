# Load Balancers on AWS

## Types of Load Balancers on AWS
1. Application Load Balancer (ALB)
* Operates at the Layer 7 (Application Layer)
* It supports HTTP, HTTPS and WebSocket protocol.
* Routing based on the path in URL, hostname in URL and query string in URL.
* ALB are a great fit for microservices and container-based applications.
* The application server doesn't see the IP of the client directly. The true IP of the client is inserted in the header X-Forwarded-For.

2. Network Load Balancer (NLB)
* Operates at the Layer 4 (Network Layer).
* It supports TCP, TLS (Secure TCP) and UDP protocol.
* Handle millions of requests per second.
* Ultra-low latency => used for extreme performance.
* NLB has one static IP per AZ and supports assigning Elastic IP (good for whitelisting IP use cases).
* Health check support TCP, HTTP and HTTPS Protocols.

3. Gateway Load Balancer (GLB)
* Operates at Layer 3 (Network Layer)
* Deploy, scale and manage a fleet of 3rd party network virtual appliances in AWS.
* Example: Firewall, Intrusion detection, Deep packet inspection etc.
* Combine the following functions - i) Transparent Network Gateway: single entry/exit for all traffic ii) Load Balancer: distribute traffic to virtual appliances.
* Use the GENEVE protocol on port 6081.


## ALB Target Groups
1. EC2 Instances
2. ECS Tasks
3. Lambda functions
4. IP Address - Private IP Address

## NLB Target Groups
1. EC2 Instances
2. IP Addresses - must be Private IP Addresses
3. Application Load Balancer

## GLB Target Groups
1. EC2 Instances
2. IP Addresses - must be Private IP Addresses

## Sticky Session (Session Affinity)
1. Implement stickiness so that the same client is always redirected to the same instance behind a load balancer.
2. This works for ALB and NLB.

## Cross Zone Load Balancing
1. Without Cross Zone Load Balancing: Requests are distributed in the instances of the ELB.
2. With Cross Zone Load Balancing: Each load balancer instance distributes evenly across all registered instances in all AZ.

## SSL - Server Name Indication (SNI)
1. SNI solves the problem of loading multiple SSL certificates onto one web server (to serve multiple websites).
2. It requires the client to indicate the hostname of the target server in the initial SSL handshake.
3. The server will find the correct certificate or return the default one.
4. It only works for ALB and NLB.

## Connection Draining / Deregistration Delay
1. It is time to complete "in-flight requests" while the instance is de-registering or unhealthy.
2. Stops sending new requests to the EC2 instance which is de-registering.
3. Between 1 to 3600 seconds, default 300 seconds.
4. Can be disabled (set value to 0)

## 
1. With
