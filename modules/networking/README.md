# Networking Module

This module manages the creation of VPCs and Subnets, allowing for the creation of both private and public subnets.

1. Create a VPC within given CIDR block
2. Allow an user to provide configuration of multiple subnets:
   2.1 The user should be able to mark a subnet as public and private
   2.2 The user should be able to provide AWS AZ
   2.3 The user should be able to provide CIDR blocks
    2.3.1 If at least one subnet is public, deploy an IGW
    2.3.2 We need to associate the public subnets with public RTB


Example usage:
```
module "vpc" {
  source = "./modules/networking"

  vpc_config = {
    cidr_block = "10.0.0.0/16"
    name       = "your_vpc"
  }

  subnet_config = {
    subnet_1 = {
      cidr_block = "10.0.0.0/24"
      az         = "eu-west-1a"
    }
    subnet_2 = {
      cidr_block = "10.0.1.0/24"
      public     = true
      az         = "eu-west-1b"
    }
  }
}
```