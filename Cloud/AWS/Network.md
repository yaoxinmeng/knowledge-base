## Subnet segmentation
For best practice, we adopt a three-tier network architecture:
1. Web Tier
2. Application Tier
3. Data Tier
In this architecture, only services in the Web Tier are accessible from the internet, and only through a load balancer. Most of the backend services go into Application Tier, while databases go into the Data Tier. Usually, subnets of the Application Tier allow outbound access to the Internet (in some cases even this may not be allowed), whereas subnets in the Data Tier strictly have no inbound or outbound access to the public internet. Note that all the subnets in these three tiers should be **private subnets**.

In addition to the subnets in these tiers, there are a few other subnets that should be provisioned for the following items:
1. Application Load Balancer (ALB)
2. NAT Gateway
3. Network Firewall
These subnets are **public subnets**, since they require direct access to the internet.

## Subnet Sizing
Subnet sizing depends on the number of IP addresses that are required within each subnet (see [[CIDR]]). As best practice, do not over-allocate CIDR blocks for subnets (i.e. if there are only 8 instances running in a subnet, a CIDR block of `X.X.X.X/28`, providing 11 usable IP addresses, will be sufficient).

Assuming we are deploying the network across 3 Availability Zones (for redundancy and high availability) and using a VPC with CIDR block `10.0.0.0/16`:

```
10.0.0.0/16 - VPC
	10.0.0.0/18 - AZ 1
	10.0.64.0/18 - AZ 2
	10.0.128.0/18 - AZ 3
	10.0.192.0/18 - Spare
```

Using AZ 1 as example, we can size the 3 private subnets and 3 public subnets outlined in the previous section as such:

```
10.0.0.0/18 - AZ 1
	10.0.0.0/19 - Public
		10.0.0.0/21
			10.0.0.0/27 (ALB)
		10.0.8.0/21
			10.0.8.0/27 (NAT)
		10.0.16.0/21
			10.0.16.0/27 (Firewall)
		10.0.24.0/21 - Spare
	10.0.32.0/19 - Private
		10.0.32.0/21
			10.0.32.0/24 (Web)
		10.0.40.0/21
			10.0.40.0/24 (Application)
		10.0.48.0/21
			10.0.48.0/24 (Data)
		10.0.56.0/21 - Spare
```

Repeating the process for each AZ, we obtain the following CIDR blocks for each type of subnet:

| Subnet Name | Type    | CIDR Blocks                                      |
| ----------- | ------- | ------------------------------------------------ |
| ALB         | Public  | 10.0.0.0/27 <br>10.0.64.0/27 <br>10.0.128.0/27   |
| NAT         | Public  | 10.0.8.0/27 <br>10.0.72.0/27 <br>10.0.136.0/27   |
| Firewall    | Public  | 10.0.16.0/27 <br>10.0.80.0/27 <br>10.0.144.0/27  |
| Web         | Private | 10.0.32.0/24 <br>10.0.96.0/24 <br>10.0.160.0/24  |
| Application | Private | 10.0.40.0/24 <br>10.0.104.0/24 <br>10.0.168.0/24 |
| Data        | Private | 10.0.48.0/24 <br>10.0.112.0/24 <br>10.0.176.0/24 |

The above CIDR blocks are only recommended values - these should be reduced if there are fewer instances (e.g. if you only have 3 databases, then a CIDR block of `X.X.X.X/28`, the smallest AWS allows, might be sufficient for the Data subnet). On the other hand, if the application layer needs to scale, then the CIDR block can be expanded up to `X.X.X.X/21`, which accommodates up to 2043 usable IP addresses.

## Network Architecture
The diagram shows AZ 1. The other AZs repeat the same layout with their own firewall endpoint and NAT Gateway, and all share one Internet Gateway.

```mermaid
flowchart TD
    Internet([Internet]) <--> IGW[Internet Gateway]
    IGW <--> FW
    subgraph AZ1["Availability Zone 1"]
        subgraph Public["Public subnets"]
            FW["Network Firewall<br>10.0.16.0/27"]
            ALB["ALB<br>10.0.0.0/27"]
            NAT["NAT Gateway<br>10.0.8.0/27"]
        end
        subgraph Private["Private subnets"]
            Web["Web<br>10.0.32.0/24"]
            App["Application<br>10.0.40.0/24"]
            Data[("Data<br>10.0.48.0/24")]
        end
        FW <--> ALB
        NAT <--> FW
        ALB --> Web
        Web --> App
        App --> Data
        Web -.->|outbound| NAT
        App -.->|outbound| NAT
    end
```

- **Inbound:** Internet Gateway, firewall, ALB, Web, Application, Data
- **Outbound:** Web or Application, NAT Gateway, firewall, Internet Gateway

### Route tables
Every route table also has the local route, `10.0.0.0/16` to Local.

| Route table for  | Destination                                                            | Target                           |
| ---------------- | ---------------------------------------------------------------------- | -------------------------------- |
| Internet Gateway | ALB and NAT subnets of each AZ (AZ 1: `10.0.0.0/27` and `10.0.8.0/27`) | Firewall endpoint in the same AZ |
| Firewall         | `0.0.0.0/0`                                                            | Internet Gateway                 |
| ALB, NAT         | `0.0.0.0/0`                                                            | Firewall endpoint in the same AZ |
| Web, Application | `0.0.0.0/0`                                                            | NAT Gateway in the same AZ       |
| Data             | None                                                                   | None, so no internet access      |

The Internet Gateway needs the NAT subnet routes as well as the ALB ones. Without them, replies to outbound traffic skip the firewall, which then sees only half of each connection and can drop it.

### Other tools
The design also uses CloudFront, WAF (web application firewall) and DNS Firewall, which sit outside the subnets.
