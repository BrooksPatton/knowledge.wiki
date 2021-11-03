# Elastic File System

More expensive, however it is available across different availability zones.

We also only pay for what we use on it.

Every instance can mount the EFS at the same time.

Uses NFSv4 protocol.

Security groups are used to control access to NFS since it's a network drive.

Set the performance mode at creation

- general purpose
- performance
- throughput
- storage tiers

## Setting up EFS onto an instance

- [First, install the EFS client on the system](https://docs.aws.amazon.com/efs/latest/ug/installing-amazon-efs-utils.html#installing-efs-utils-amzn-linux)
- Create the mount directory
- Mount the EFS drive to the image
