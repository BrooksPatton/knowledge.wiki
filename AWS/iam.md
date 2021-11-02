Immediately after creating a new AWS account, the first thing to do is to set up IAM.

# Secure the root account

First set up MFA for the root account. I’m using a Yubikey using standard code creation system. Using the Yubikey itself is supported by AWS, but is not supported on Safari on the iPad which I sometimes would log in as (at least until I get a new notebook)

# Create an admin account

Create a new account that we will be using for all actions on AWS using IAM and create (or give the account an existing) admin group. This group will provide admin full access to AWS, which is exactly the same as the root user, however if this user gets compromised it’s easier to reset and recover.

# Roles

A role is like a system user, it will be used by an AWS service (for example EC2) which will give it permissions just like a normal user.

# Security

## Credential Report

Can download a credential report that shows information about an account including if they have MFA turned on, and when they last logged in and other information.

## Access Advisor

Can be found in a single user view. 

Shows what services the user has been accessing, how long ago, what permission was used, and what they haven't been using but have access to.

This can help us determine what services to remove access to.