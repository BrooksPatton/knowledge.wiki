# AWS

## Questions

- [ ] Are Readers in databases read only?

## Drills

- IAM
  - Users
    - Create
    - Delete
    - View MFA status
    - Get Key and Secret for CLI
  - Groups
    - Create
    - Delete
    - Add users to
    - Remove users from
  - Policies
    - Create
    - Delete
    - Add to users
    - Add to groups
    - Remove from users
    - Remove from groups
  - Roles
    - Create
    - Delete
    - Connect a Role to an EC2 instance
- Cloudshell
  - Launch a shell through the browser
- Budget
  - Set up a budget alarm
- EC2
  - Spin up an EC2 instance
  - Spin up an EC2 instance with user data
  - Security Groups
    - Allow web traffic into EC2 instances
  - SSH into an EC2 instance
  - EBS
    - Create an EBS
    - Delete an EBS
    - Connect an EBS to an EC2 instance
  - Create an AMI
  - Delete an AMI
  - Load Balancers
    - Application
      - Create an Application Load Balancer
      - Delete an Application load balancer
      - Create a target group
      - delete a target group
      - point an application load balancer at two ec2 instances depending on the path
  - auto-scaling groups
    - create
    - delete
- EFS
  - Create an EFS
  - Delete an EFS
  - Connect an EFS to an EC2 instance
- rds
  - create a postgres database
  - connect to database remotely
- elasticache
  - create an elasticache database
  - connect to an elasticache database remotely
- route 53
  - transfer a domain
  - set up a hosted zone
  - create a subdomain for an ec2 instance
  - create a subdomain for a load balancer as an alias record
  - create a subdomain for a database

## Scrimmages

- Write an automated script that will routinely check all users and ensure that MFA is set.
- Set up a network of EC2 instances where the code servers can only be connected to by ssh through a bastion server
