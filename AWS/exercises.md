# Exercises for Learning / Praciticing AWS

## Drills

### Budget

- [ ] Setting an alert

### IAM

- [ ] Creating new users
  - [ ] cli
  - [ ] console
- [ ] Creating Roles
  - [ ] cli
  - [ ] console
- [ ] Creating groups for different users
  - [ ] cli
  - [ ] console
- [ ] Running reports to check authentication security
- [ ] Assigning permissions to groups
  - [ ] console
  - [ ] cli

### EC2

- [ ] Spinning up an EC2 instance
  - [ ] console
  - [ ] cli
- [ ] listing instances on the cli
- [ ] stopping instances
  - [ ] console
  - [ ] cli
- [ ] terminating instances
  - [ ] console
  - [ ] cli
- [ ] Writing a user data script for bootstrapping an EC2 instance
- [ ] Connecting to the instance via SSH
- [ ] Start an EC2 instance with an instance store

#### Security Groups

- [ ] Creating a security group
  - [ ] console
  - [ ] cli

#### EBS

- [ ] Creating an EBS
  - [ ] console
  - [ ] cli
- [ ] Adding an EBS to an instance
  - [ ] console
  - [ ] cli
- [ ] Mounting an EBS from within an instance
- [ ] creating a snapshot
  - [ ] console
  - [ ] cli

#### AMI

- [ ] Create an AMI
- [ ] Launch an instance from an AMI
  - [ ] console
  - [ ] cli

#### Load Balancers

- [ ] Create an Application load balancer and connect to three EC2 instances
  - [ ] console
  - [ ] cli

### EFS

- [ ] Create an EFS
  - [ ] console
  - [ ] cli
- [ ] mount an EFS to an image
  - [ ] console from EFS
- [ ] Delete an EFS drive
  - [ ] console
  - [ ] cli

## drill combos

- [ ] copy an EBS volume from an instance on one availability zone to another
- [ ] write a script that will terminate all instances in a region
- [ ] provision an EBS volume and attach it to at least 2 instances at the same time
- [ ] Create three simple micro web applications each running on a different EC2 instance listening to different routes. Then create an Application Load Balancer to forward traffic to each instance based on the URI path
