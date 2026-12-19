
# Dynamic Web Application Hosting on AWS Using Reverse Proxy and Auto Scaling

## 📌 Project Overview

Deployed a PHP-based Student Management System on AWS using a custom VPC, Nginx Reverse Proxy, Apache Web Server and Amazon RDS MySQL. Implemented automated instance provisioning, load balancing, private application hosting and infrastructure monitoring.

## 🛠️ Tools & Technologies

- **Cloud Platform:** Amazon Web Services (AWS)
- **Operating System:** Ubuntu Linux
- **Web Servers:** Nginx, Apache
- **Programming & Scripting:** PHP, Bash
- **Frontend:** HTML, CSS, JavaScript
- **Database:** MySQL, SQL, PDO
- **Version Control:** Git, GitHub
- **Monitoring:** Amazon CloudWatch, SNS

## 🏗️ Project Architecture

![AWS Architecture](architecture/aws-architecture.png)

The architecture separates the public reverse proxy layer from the private application and database layers, with controlled network access, automated scaling and centralized monitoring.

## ☁️ AWS Services Used

### Networking

| Service | Purpose |
|---|---|
| VPC | Isolated cloud network |
| Subnets | Public and private network separation |
| Internet Gateway | Public internet connectivity |
| NAT Gateway | Outbound connectivity for private EC2 |
| Route Tables | Network traffic routing |
| Security Groups | Restricted network access |

### Compute & Database

| Service | Purpose |
|---|---|
| EC2 | Nginx and Apache application hosting |
| EBS | Persistent block storage |
| Launch Template | Automated EC2 configuration |
| Auto Scaling Group | Dynamic Nginx instance scaling |
| Application Load Balancer | HTTP traffic distribution |
| RDS MySQL | Managed relational database |

### DNS & Monitoring

| Service | Purpose |
|---|---|
| Route 53 | Custom domain and DNS resolution |
| CloudWatch | Infrastructure monitoring and alarms |
| SNS | Email notification configuration |

## 🔄 Application Workflow

```mermaid
flowchart TD
    A[User / Browser] -. DNS Lookup .-> B[Route 53]
    B -. ALB Address .-> A
    A -->|HTTP 80| C[Application Load Balancer]
    C --> D[Nginx Reverse Proxy - ASG]
    D -->|HTTP 80| E[Private Apache EC2 - PHP]
    E <-->|MySQL 3306| F[Amazon RDS MySQL]
    G[Launch Template] -. Automated Provisioning .-> D
    D -. Metrics .-> H[CloudWatch]
    E -. Metrics .-> H
    C -. Metrics .-> H
    H --> I[Amazon SNS]
    I --> J[Email Notification]
```

## 🌐 Network Architecture

- Created a custom VPC in the Hyderabad region.
- Configured two public and two private subnets across two Availability Zones.
- Implemented Internet Gateway and NAT Gateway connectivity.
- Configured separate public and private route tables.
- Restricted communication using Security Groups.
- Hosted the PHP application and database privately.

## 🐧 Linux Application Deployment

- Configured Ubuntu EC2 instances.
- Installed Apache, PHP, Git and MySQL Client.
- Cloned the application source code from GitHub.
- Deployed PHP files into Apache's document root.
- Configured database connectivity using environment variables.
- Verified application availability using Linux commands.

## 🔀 Nginx Reverse Proxy

Configured Nginx as a reverse proxy to forward incoming requests from the Application Load Balancer to the private Apache server.

```nginx
server {
    listen 80;
    server_name _;

    location / {
        proxy_pass http://PRIVATE_APACHE_IP;
    }
}
```

Automated Nginx installation and reverse proxy configuration using a Bash script in the EC2 Launch Template User Data.

## ⚖️ Auto Scaling & Load Balancing

Configured an Application Load Balancer and Auto Scaling Group to manage incoming traffic and Nginx instance capacity.

| Configuration | Value |
|---|---|
| Instance Type | t3.micro |
| Minimum Capacity | 1 |
| Desired Capacity | 1 |
| Maximum Capacity | 3 |
| CPU Target | 50% |
| Protocol | HTTP |
| Port | 80 |

The Auto Scaling Group uses the Launch Template to provision Nginx instances automatically. The ALB distributes traffic to registered targets and monitors their health.

## 🗄️ Database Configuration

- Configured Amazon RDS MySQL in private subnets.
- Disabled public database access.
- Established connectivity between Apache and RDS.
- Imported the student database containing eight tables.
- Restricted MySQL access through Security Groups.

## 🔒 Security Implementation

| Source | Destination | Port |
|---|---|---|
| Authorized clients | Application Load Balancer | 80 |
| Application Load Balancer | Nginx | 80 |
| Nginx | Private Apache | 80 |
| Private Apache | RDS MySQL | 3306 |

The private application server and database are not directly exposed to the public internet.

## 📊 Monitoring & Alerts

Configured CloudWatch alarms for:

- EC2 CPU utilization
- EC2 status check failure
- ALB unhealthy targets
- Auto Scaling target tracking

Integrated Amazon SNS and confirmed the email subscription for infrastructure notifications.


## 📸 Project Implementation Screenshots

### EC2 Instances
![EC2](screenshots/screenshots/01-ec2-instances.png)

### Launch Template
![Launch Template](screenshots/screenshots/02-launch-template.png)

### Security Groups
![Security Groups](screenshots/screenshots/03-security-groups.png)

### Application Load Balancer
![ALB](screenshots/screenshots/04-application-load-balancer.png)

### Target Group Health
![Target Group](screenshots/screenshots/05-target-group-health.png)

### Auto Scaling Group
![ASG](screenshots/screenshots/06-auto-scaling-group.png)

### RDS MySQL
![RDS](screenshots/screenshots/07-rds-mysql.png)

### SNS Email Subscription
![SNS](screenshots/screenshots/08-sns-subscription.png)

### CloudWatch Alarms
![CloudWatch](screenshots/screenshots/09-cloudwatch-alarms.png)

### Website Output
![Website](screenshots/screenshots/10-website-output.png)

### Route 53 Hosted Zone
![Route 53](screenshots/screenshots/11-route53-hosted-zone.png)



## 🎯 Final Application Output

Successfully deployed the Student Management System on AWS and verified website accessibility through a custom domain.

![Website Output](screenshots/10-website-output.png)

## 🚀 Project Outcomes

- Private application and database hosting
- Automated Nginx instance provisioning
- Load balancing and healthy target registration
- CPU-based Auto Scaling configuration
- Custom domain-based application access
- Infrastructure monitoring and alert configuration

## 📚 Key Learnings

AWS Cloud Architecture | Linux Administration | Bash Scripting | Networking | Reverse Proxy | Auto Scaling | Load Balancing | Database Connectivity | Infrastructure Monitoring | Troubleshooting

## 🔮 Future Enhancements

- HTTPS using AWS Certificate Manager
- Infrastructure as Code using Terraform
- CI/CD automation using Jenkins
- Multi-AZ RDS deployment
- Private application tier Auto Scaling
- AWS Secrets Manager integration
- Load testing and scaling validation
- Database write and alarm notification testing

## 👩‍💻 Author

**Sangavi Selvam**

Aspiring Cloud & DevOps Engineer

GitHub: https://github.com/Sangavi-Sel
