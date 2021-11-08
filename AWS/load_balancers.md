# Load Balancers

- Can be set to spread traffic across each server round robin style, or by stickiness (send the same client to the same server)
- By default the load balancers will ignore what the availability zone is and load balance across all of the zones.
	- Application Load Balancer is always on for cross availability zones, and cannot be turned off
	- Network Load Balancer is disables by default, but can be turned on but will cost money to transfer data across availability zones

## Connection Draining (Deregistration Delaying)

A delay that the load balancer puts into place when the instance fails health checks to allow any requests in flight to finish before stopping sending any traffic to the target.

## Kinds

### Application

Load balances to multiple HTTP applications across machines using target groups or to multiple applications on the same machine running on containers.

Also supports HTTP/2 and Websockets.

It can route to different applications depending on the path, domain name, and/or query strings and headers.

Can route to

- EC2 instances
- ECS tasks
- Lambda functions
- Private IP addresses

Has an expected 400 ms latency

Does not have a static IP, instead has a static hostname

Can have multiple TLS certificates associated with it.

### Network

Can forward any TCP and UDP traffic

Lower latency, aroudn 100 ms

Supports elastic IPs

No static hostname provided

Can have multiple multiple TLS certificates associated with it

### Gateway

All traffic is sent through wherever the Gateway load balancer is pointing at before sending the data to the true destination (often another load balancer). This is great for analyzing network traffic.
