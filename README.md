# GUVI-AWS-3-Tier-Architecture
GUVI AWS Project 01 - Three Tier Architecture


## Project Overview

This project demonstrates the deployment of a scalable, secure, and high-performance web application using a Three-Tier Architecture on Amazon Web Services (AWS).

The architecture separates the application into three layers:

1. **Web Tier:** Nginx running on an Amazon EC2 instance.
2. **Application Tier:** Python Flask application running on a private EC2 instance.
3. **Database Tier:** Amazon RDS MySQL database.

## AWS Services Used

- Amazon VPC
- Public and Private Subnets
- Internet Gateway (IGW)
- NAT Gateway
- Elastic IP
- Amazon EC2
- AWS IAM Role
- AWS Systems Manager Session Manager
- Application Load Balancer (ALB)
- Security Groups
- Amazon RDS MySQL
- Nginx
- Python Flask
- GitHub

## Network Architecture

- **VPC Name:** GUVI-3-Tier-VPC
- **VPC CIDR:** 10.0.0.0/16
- **AWS Region:** ap-south-1 (Mumbai)
- **Availability Zones:** ap-south-1a and ap-south-1b

### Subnet Configuration

| Subnet | CIDR | Availability Zone |
|---|---|---|
| Public-Web-1 | 10.0.0.0/23 | ap-south-1a |
| Public-Web-2 | 10.0.2.0/23 | ap-south-1b |
| Private-App-1 | 10.0.4.0/23 | ap-south-1a |
| Private-App-2 | 10.0.6.0/23 | ap-south-1b |
| Private-DB-1 | 10.0.8.0/23 | ap-south-1a |
| Private-DB-2 | 10.0.10.0/23 | ap-south-1b |

## Three-Tier Architecture

### 1. Web Tier

- Amazon EC2 instance running Amazon Linux 2023.
- Nginx installed and configured.
- Hosts the feedback form.
- Public Application Load Balancer distributes incoming HTTP traffic.

### 2. Application Tier

- Private Amazon EC2 instance.
- Python Flask application.
- Application listens on port 5000.
- Internal Application Load Balancer forwards requests to the application.
- AWS Systems Manager Session Manager provides instance access.

### 3. Database Tier

- Amazon RDS MySQL.
- Database name: `feedbackdb`.
- Table name: `feedback`.
- Database deployed in private DB subnets.
- Application connects to the database through MySQL port 3306.

## Load Balancers

| Load Balancer | Type | Listener |
|---|---|---|
| GUVI-Public-ALB | Internet-facing | HTTP : 80 |
| GUVI-Internal-ALB | Internal | HTTP : 5000 |

## Application Request Flow

Browser → Public ALB → Web EC2 (Nginx) → Internal ALB → App EC2 (Flask) → RDS MySQL.

## Security Configuration

Security Groups restrict communication between the tiers:

- Public ALB accepts HTTP traffic on port 80.
- Web EC2 accepts HTTP traffic from the public ALB.
- Internal ALB accepts application traffic from the Web Tier.
- App EC2 accepts traffic on port 5000 from the Internal ALB.
- RDS accepts MySQL traffic on port 3306 from the App Tier.

## Application Testing

The following functionality was tested:

- Public ALB access to the feedback form.
- Nginx reverse proxy communication.
- Internal ALB connectivity to the Flask application.
- Feedback submission through the application.
- MySQL database connection.
- Successful feedback record insertion and SQL verification.

## Project Files

| File | Description |
|---|---|
| `index.html` | Feedback form frontend |
| `app.py` | Python Flask application |
| `nginx.conf` | Nginx configuration |
| `App.md` | Application-tier documentation |
| `DB.md` | Database documentation |
| `proxy.md` | Reverse proxy documentation |

## Live Application

[Open the GUVI Feedback Application](http://GUVI-Public-ALB-1940832889.ap-south-1.elb.amazonaws.com)

## Project Deliverables

- AWS project documentation with implementation screenshots.
- AWS three-tier architecture diagram.
- GitHub source code repository.
- Application testing and database verification evidence.

**Note:** Database credentials are not included in this public repository.
