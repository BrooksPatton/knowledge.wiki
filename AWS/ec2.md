# EC2

## External Links

- [[auto scaling groups]]
- [[ebs]]
- [[load balancers]]
- [[SecurityGroups]]

# Initial Configuration

We can use the `User Config` to set up a initial configuration on launch

### User Config

Script that will run as root when the instance is first created.

Note that this must begin with a shbang `#!/bin/bash` in order to run.

# Networking

On reboot, or stopping and starting instances the public IP Address will be changed.

The private IP Address will not be changed

# Budget

When the instance is not running we are not paying for anything besides the storage that might be being taken up.

# Types of EC2 Instances

Naming Convention

m5.2xlarge

`m` - the instance class / family

`5` - The generation. As AWS releases new hardware they will also increment the generation

`2xlarge` - The size within the instance class / family

## Types

### General Purpose

Good for everything, not specialized for any specific kinds of tasks

### Compute

Great for CPU bound projects

### Memory

Fast memory performance

### Storage

Great for accessing the local SSD storage quickly

### Accelerated

Uses hardware accelerators and/or co-processors like GPU's

[Amazon EC2 Instance Comparison](https://instances.vantage.sh/)

# Purchasing Instances

We can purchase instances which will get us a cheaper rate however we need to reserve the instance for a long time

## Options

- Reserved (minimum 1 year)
  - 75% discount depending on the reservation period and if the money is all payed up front or not
- Spot (less reliable than reserved but cheaper also)
  - Up to 90% discount
  - Can lose them if the price we are willing to pay goes down below the current spot price which changes constantly
- Dedicated host (booking an entire physical server
- Dedicated Instance
  - Dedicated physical server however you don't choose what the hardware is and it changes as long as you don't have anything running on it

# On Demand (Default)

Pay per second after the first minute

Can delete any time

# Instance Store

This is a physical hard drive attached to the computer that the instance is on. Since we cannot promise what computer the instance will run on, the instance store is ephemeral and will be lost when the instance is shut down.

The benefits are that it is super fast.
