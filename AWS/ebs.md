# Elastic Block Store (EBS)

Allows us to have permanent storage that are available even if the EC2 instance is terminated

- It's a network drive
- Can be attached and detached quickly
- Locked to availability zones
- Can snapshot to copy to another availability zone
- Can increase size over time
- Can be left unattached if necessary

## to mount an EBS drive to an instance

- `sudo lsblk -f` to verify that the drive exists
- `sudo file -s /dev/xvdf` to verify if it has a file system on it or not
- `sudo mkfs -t xfs /dev/xvdf` to create a file system on the drive
- `sudo mkdir /data` to create a mount point
- `mount /dev/xvdf --target /data/` to mount the drive to the mount point

At this point we can cd into the drive and use it for whatever we want

## Snapshots

We can snapshot to create a backup at any point in time, even if the instance has the volume mounted.

## Types

Different types of drives can be used for tuning performance for cost, IOPS, and/or size

PIOPS (Provisioned IOPS) support multi-instance attachments. This only works within the same availability zone.

Has to be a special cluster-aware file system.
