# Networking Module

This module manages the creation of VPCs and Subnets, allowing for the creation of both private and public subnets.

1. Create a VPC within given CIDR block
2. Allow an user to provide configuration of multiple subnets:
2.1 The user should be able to mark a subnet as public and private
2.2 The user should be able to provide AWS AZ
2.3 The user should be able to provide CIDR blocks
2.3.1 If at least one subnet is public, deploy an IGW
2.3.2 We need to associate the public subnets with public RTB
