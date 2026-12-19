# ShopSmart: Highly Available Web Application on AWS

A shop website that stays up when a server fails. It runs on EC2 servers in private subnets behind an Application Load Balancer, with an Auto Scaling Group that keeps two servers running and replaces any that fail. I built and tested it by hand in the AWS console, in the Sydney region (ap-southeast-2).

## Architecture

![Architecture Diagarm](ShopSmart-Architecture.drawio.png)

Visitors reach an Application Load Balancer in the public subnets. The load balancer sends them to Nginx web servers in the private subnets, across two Availability Zones. The web servers have no public IP. I log in to them through a bastion host that only accepts SSH from my IP. Outbound traffic from the private servers goes through a NAT gateway.

## What I built

| Area | Resources |
|---|---|
| Network | VPC `10.30.0.0/16`, two public and two private subnets, internet gateway, NAT gateway, route tables |
| Security | Security groups for the first test server, the load balancer, the bastion and the app servers |
| Compute | EC2 (Ubuntu 24.04, t3.micro) running Nginx, plus a bastion host |
| Storage and backup | EBS volume, snapshot and restore, golden AMI, Data Lifecycle Manager policy |
| Scaling and traffic | Launch template, target group, Application Load Balancer, Auto Scaling Group (min 2, desired 2, max 4) with CPU target tracking at 50% |
| Alerts | SNS topic that emails me when the group launches or terminates a server |

## IP plan

| Subnet | CIDR | Zone | Type |
|---|---|---|---|
| shopsmart-public-a | 10.30.1.0/24 | ap-southeast-2a | Public |
| shopsmart-public-b | 10.30.2.0/24 | ap-southeast-2b | Public |
| shopsmart-app-a | 10.30.11.0/24 | ap-southeast-2a | Private |
| shopsmart-app-b | 10.30.12.0/24 | ap-southeast-2b | Private |

## Security groups

| Group | Inbound | Used by |
|---|---|---|
| shopsmart-temp-sg | SSH 22 and HTTP 80 from my IP | First server |
| shopsmart-alb-sg | HTTP 80 and HTTPS 443 from anywhere | Load balancer |
| shopsmart-bastion-sg | SSH 22 from my IP | Bastion |
| shopsmart-app-sg | HTTP 80 from the load balancer group, SSH 22 from the bastion group | Auto Scaling servers |

## Steps

1. Create the VPC
2. Create four subnets
3. Set up networking: internet gateway, route tables, NAT gateway
4. Create security groups
5. Launch the first EC2 server and install the ShopSmart site with Nginx
6. Configure EBS, snapshot and restore, golden AMI, and lifecycle backups
7. Create the launch template and target group
8. Create the Application Load Balancer
9. Create the Auto Scaling Group
10. Set up SNS email alerts and test high availability

The terminal commands I ran are in [commands.md](commands.md). The proof screenshots for each step are in [screenshots](screenshots/), and the full write-up is in [docs](docs/).

## Tests

| Test | Result |
|---|---|
| Opened the load balancer DNS name | ShopSmart page loaded |
| Checked the target group | Two healthy targets, one in each zone |
| Curl to a private server from my laptop | Timed out, so only the load balancer can reach it |
| Terminated one instance | Site stayed up and the group launched a replacement |
| Stopped Nginx on one server | Target turned Unhealthy and the group started a new server |
| Stopped and started an instance | EBS data was still there |
| Created a volume from a snapshot | Test file read correctly |
| Launched a server from the AMI | Page served with nothing installed |
| Confirmed the SNS email | Email arrived after a launch or terminate |


## Author

Sainath Raghunath Dhage
[LinkedIn](https://linkedin.com/in/sainath-dhage-devops) · [GitHub](https://github.com/sainath08102003)