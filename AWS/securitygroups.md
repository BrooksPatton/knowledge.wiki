# Security Groups

Basically a firewall

An auto deny all is placed at the end, so the only rules that need to be created are the allow rules.

Security groups can reference IP addresses or other security groups.

Keep a separate security group for SSH access

Security groups can allow other security groups as a source. This is great for load balancers as it allows anything that the other security group has set up right on through.