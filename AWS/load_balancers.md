# Load Balancers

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
