VPC Setup
-created a vpc named aws-networking-vpc with CIDR block 10.0.0.0/16
-created 1 public subnet and 1 private subnet across 2 Availability Zones
-Attached an Internet Gateway to the VPC

NAT Gateway
-A NAT Gateway would be placed in the public subnet
-it allows instances in the private subnet to access the internet
-Not created to avoid charges on Free Tier

Security Group
-created my-security-group attached to my aws-networking-vpc
-allowed inbound HTTP(port 80) and SSH(port 22)
-outbound traffic:all allowed

Networking ACL(NACL)
-created networking-acl attached to aws-networking-vpc
-Inbound rules:Allow HTTP(80) and SSH(220
-Outbound rules:Allow all traffic



