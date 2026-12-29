## Structure
```mermaid
flowchart TD
    Region --> VPC["VPC (one CIDR block)"]
    VPC --> IGW["Internet Gateway"]
    VPC --> Public["Public subnet"]
    VPC --> Private["Private subnet"]
    Public --> RT1["Route table: 0.0.0.0/0 to Internet Gateway"]
    Private --> RT2["Route table: 0.0.0.0/0 to NAT Gateway, or no internet route"]
```

## VPC
- Each VPC must be defined within a region
- Each VPC must be allocated a [[CIDR]] block

## Subnet
- Each **Subnet** sits in exactly one Availability Zone
- Each **Subnet** can be either
	- *Private* - instances are assigned only a private IP address, and can reach the internet only through a **NAT Gateway**
	- *Public* - the route table has a route to an **Internet Gateway**. An instance also needs a public IP address to use it\*

\* *Lambda functions attached to a VPC are only assigned private IP addresses, even in a public subnet*

## Route table
- Each **Subnet** uses one **Route Table**; if none is assigned, it uses the **main route table** of the VPC
- Each **Route Table** can be assigned to multiple subnets, and contains one or more **Routes**

See [[Network]] for a full design that uses these pieces.
