# AWS Multi-Tier VPC Architecture

[![AWS](https://img.shields.io/badge/AWS-Cloud-orange?logo=amazon-aws)](https://aws.amazon.com/)
[![VPC](https://img.shields.io/badge/VPC-Networking-blue)](https://aws.amazon.com/vpc/)
[![Security](https://img.shields.io/badge/Security-Hardened-green)](https://aws.amazon.com/security/)

A production-ready, secure **multi-tier VPC architecture** design for AWS with complete network isolation, controlled internet access, and zero public exposure for application and database servers.

## 🏗️ Architecture Overview

This architecture implements a **3-tier design** with:
- **Nginx Jump Server** acting as reverse proxy and SSH bastion
- **Private Application Servers** with no public IPs
- **Isolated Database Layer** with no internet access
- **NAT Gateway** for controlled outbound internet access
- **VPC Endpoints** for private AWS service access (S3)
- **VPC Flow Logs** for complete traffic observability

![VPC Architecture Diagram](diagrams/vpc-architecture.png)

---

## 📚 Documentation

### Core Documentation
- **[Complete Architecture Guide](docs/architecture.md)** - Detailed documentation covering:
  - Network structure and CIDR blocks
  - Security groups and NACLs configuration
  - Traffic flow patterns (inbound, outbound, AWS services)
  - High availability design across multiple AZs
  - Cost optimization strategies
  - Step-by-step implementation guide

### Additional Resources
- **[Cross-Account S3 Access Guide](docs/cross-account-s3.md)** - Configure S3 access across AWS accounts

---

## 🔐 Key Security Features

- ✅ **Zero Public Exposure** - App servers and databases have no public IPs
- ✅ **Least Privilege Access** - Security groups use source/destination SG references
- ✅ **Private AWS Service Access** - S3 VPC endpoint keeps traffic on AWS backbone
- ✅ **Full Traffic Visibility** - VPC Flow Logs capture all network traffic
- ✅ **Jump Server Security** - Single controlled entry point for SSH access
- ✅ **Multi-Layer Defense** - Security Groups + NACLs + Route Tables

---

## 🌐 Network Structure

| Component | CIDR Block | Purpose | Public IP |
|-----------|------------|---------|-----------|
| **VPC** | `10.0.0.0/16` | Main network (65,536 IPs) | N/A |
| **Public Subnet AZ1** | `10.0.1.0/24` | Nginx Jump Server | ✅ Yes |
| **Public Subnet AZ2** | `10.0.2.0/24` | NAT Gateway | ✅ Yes |
| **Private Subnet AZ1** | `10.0.11.0/24` | Application servers | ❌ No |
| **Private Subnet AZ2** | `10.0.12.0/24` | Application servers | ❌ No |
| **DB Subnet AZ1** | `10.0.21.0/24` | Database (Primary) | ❌ No |
| **DB Subnet AZ2** | `10.0.22.0/24` | Database (Standby) | ❌ No |

---

## 🔄 Traffic Flow

### 1️⃣ Inbound Traffic (User → Application)
```
End User → Internet → Internet Gateway → Nginx Server (Public Subnet) 
→ Reverse Proxy → App Server (Private Subnet) → Database (DB Subnet)
```

### 2️⃣ Outbound Traffic (Application → Internet)
```
App Server (Private Subnet) → NAT Gateway (Public Subnet) 
→ Internet Gateway → Internet
```

### 3️⃣ AWS Service Access (Private - S3)
```
App Server (Private Subnet) → VPC Endpoint (Gateway) → S3 Bucket
(Traffic never leaves AWS network)
```

### 4️⃣ SSH/Management Access
```
Admin → Internet → Internet Gateway → Nginx Jump Server (Public Subnet)
→ SSH Jump → App Server (Private Subnet)
```

---

## 💰 Cost Estimate

**Monthly Cost (Mumbai/ap-south-1 region):**

| Component | Cost | Notes |
|-----------|------|-------|
| Nginx EC2 (t3.micro) | ~$7.50/month | Can use spot/reserved instances |
| NAT Gateway | ~$32/month | Plus data transfer charges |
| S3 VPC Endpoint | **FREE** | Gateway endpoint has no charges |
| VPC Flow Logs | Variable | CloudWatch storage costs |
| **Total** | **~$40-50/month** | Excluding data transfer |

**Cost Optimization Tips:**
- Use S3 VPC endpoint to reduce NAT Gateway data transfer costs
- Consider NAT instances instead of NAT Gateway for lower traffic scenarios
- Use VPC Flow Logs filtering to capture only rejected traffic
- Leverage EC2 reserved instances for predictable workloads

---

## 🚀 Quick Start

### Prerequisites
- AWS Account with appropriate permissions
- Basic understanding of VPC networking concepts
- AWS Console or CLI access

### Implementation Steps

1. **Review Architecture**
   - Read the [complete architecture guide](docs/architecture.md)
   - Understand the network design and security layers

2. **Create VPC and Subnets**
   - VPC: `10.0.0.0/16`
   - Public, Private, and DB subnets across 2 AZs

3. **Configure Gateways**
   - Internet Gateway for public subnets
   - NAT Gateway in public subnet (AZ2)

4. **Set Up Route Tables**
   - Public route table → Internet Gateway
   - Private route table → NAT Gateway
   - DB route table → Local only (no internet)

5. **Create Security Groups**
   - Nginx Jump Server SG
   - Application Server SG
   - Database SG

6. **Deploy Resources**
   - Launch Nginx EC2 instance in public subnet
   - Launch app servers in private subnets
   - Create RDS database in DB subnets (Multi-AZ)

7. **Configure VPC Endpoints**
   - Create S3 Gateway endpoint
   - Associate with private route tables

8. **Enable Monitoring**
   - Enable VPC Flow Logs
   - Configure CloudWatch logging

9. **Test & Verify**
   - Test inbound traffic flow
   - Verify outbound internet access via NAT
   - Confirm S3 access via VPC endpoint
   - Review Flow Logs

---

## 📋 Use Cases

This architecture is ideal for:

- **E-commerce Platforms** - Web servers in private subnets, RDS in DB subnets
- **SaaS Applications** - Multi-tenant apps with isolated database layer
- **Enterprise Applications** - Internal apps with strict security requirements
- **Microservices Architectures** - Private service communication with API Gateway
- **Compliance-Driven Workloads** - PCI-DSS, HIPAA, SOC 2 requirements

---

## 🛠️ Technologies & Services

- **AWS VPC** - Virtual Private Cloud for network isolation
- **EC2** - Nginx Jump Server and application servers
- **NAT Gateway** - Managed outbound internet access
- **VPC Endpoints** - Private AWS service access (S3 Gateway)
- **CloudWatch** - VPC Flow Logs monitoring and analysis
- **RDS** - Multi-AZ database deployment for high availability
- **Security Groups** - Stateful firewall at instance level
- **NACLs** - Stateless firewall at subnet level

---

## 🎯 Architecture Highlights

### High Availability
- ✅ Multi-AZ deployment across 2 availability zones
- ✅ RDS Multi-AZ for automatic database failover
- ✅ Distributed app servers for load balancing
- ✅ Redundant NAT Gateway option for fault tolerance

### Security Layers
1. **Network Isolation** - Public, Private, and DB subnet separation
2. **Route Tables** - Controlled traffic paths
3. **Security Groups** - Instance-level firewall rules
4. **NACLs** - Subnet-level firewall rules
5. **VPC Endpoints** - Private AWS service access
6. **Flow Logs** - Complete traffic observability

### Scalability
- Horizontal scaling of app servers across AZs
- Auto Scaling Groups for dynamic capacity
- RDS read replicas for database scaling
- CloudFront integration for global content delivery

---

## 📖 Learning Resources

- [AWS VPC Documentation](https://docs.aws.amazon.com/vpc/)
- [VPC Security Best Practices](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-best-practices.html)
- [NAT Gateway vs NAT Instance](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-comparison.html)
- [VPC Flow Logs](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html)

---

## 📝 License

This documentation is provided as-is for educational and implementation purposes.

---

## 👤 Author

**Shiwang**

Created as part of AWS cloud architecture learning and implementation.

---

## 🤝 Contributing

Feel free to fork this repository and submit pull requests for improvements or additional documentation.

---

## ⭐ Show Your Support

If you found this architecture helpful, please give it a star! ⭐

---

**Last Updated:** February 2026
