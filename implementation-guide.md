# AWS VPC Implementation Guide

## Step-by-Step AWS Console Walkthrough

This guide provides detailed instructions for implementing the multi-tier VPC architecture using the AWS Management Console.

---

## Prerequisites

- AWS Account with administrative access
- Basic understanding of networking concepts (CIDR, subnets, routing)
- AWS Console access to the desired region (e.g., ap-south-1 Mumbai)

---

## Phase 1: VPC and Subnet Creation

### Step 1: Create VPC

1. Navigate to **VPC Dashboard** in AWS Console
2. Click **Create VPC**
3. Configure:
   - **Name**: `production-vpc`
   - **IPv4 CIDR block**: `10.0.0.0/16`
   - **IPv6 CIDR block**: No IPv6
   - **Tenancy**: Default
4. Click **Create VPC**

### Step 2: Create Subnets

Create the following subnets in your VPC:

#### Public Subnets

**Public Subnet AZ1:**
- Name: `public-subnet-az1`
- VPC: `production-vpc`
- Availability Zone: `ap-south-1a`
- IPv4 CIDR: `10.0.1.0/24`

**Public Subnet AZ2:**
- Name: `public-subnet-az2`
- VPC: `production-vpc`
- Availability Zone: `ap-south-1b`
- IPv4 CIDR: `10.0.2.0/24`

#### Private Subnets

**Private Subnet AZ1:**
- Name: `private-subnet-az1`
- VPC: `production-vpc`
- Availability Zone: `ap-south-1a`
- IPv4 CIDR: `10.0.11.0/24`

**Private Subnet AZ2:**
- Name: `private-subnet-az2`
- VPC: `production-vpc`
- Availability Zone: `ap-south-1b`
- IPv4 CIDR: `10.0.12.0/24`

#### Database Subnets

**DB Subnet AZ1:**
- Name: `db-subnet-az1`
- VPC: `production-vpc`
- Availability Zone: `ap-south-1a`
- IPv4 CIDR: `10.0.21.0/24`

**DB Subnet AZ2:**
- Name: `db-subnet-az2`
- VPC: `production-vpc`
- Availability Zone: `ap-south-1b`
- IPv4 CIDR: `10.0.22.0/24`

---

## Phase 2: Internet Gateway and NAT Gateway

### Step 3: Create and Attach Internet Gateway

1. Navigate to **Internet Gateways**
2. Click **Create internet gateway**
3. Name: `production-igw`
4. Click **Create**
5. Select the IGW → **Actions** → **Attach to VPC**
6. Select `production-vpc` → **Attach**

### Step 4: Create NAT Gateway

1. Navigate to **NAT Gateways**
2. Click **Create NAT gateway**
3. Configure:
   - **Name**: `production-nat-gateway`
   - **Subnet**: `public-subnet-az2`
   - **Elastic IP**: Click **Allocate Elastic IP**
4. Click **Create NAT gateway**
5. Wait for status to become **Available** (~5 minutes)

---

## Phase 3: Route Tables

### Step 5: Create Public Route Table

1. Navigate to **Route Tables**
2. Click **Create route table**
3. Configure:
   - **Name**: `public-route-table`
   - **VPC**: `production-vpc`
4. Click **Create**
5. Select the route table → **Routes** tab → **Edit routes**
6. Add route:
   - **Destination**: `0.0.0.0/0`
   - **Target**: Internet Gateway (`production-igw`)
7. **Subnet Associations** tab → **Edit subnet associations**
8. Select: `public-subnet-az1` and `public-subnet-az2`
9. Click **Save**

### Step 6: Create Private Route Table

1. Click **Create route table**
2. Configure:
   - **Name**: `private-route-table`
   - **VPC**: `production-vpc`
3. Click **Create**
4. Select the route table → **Routes** tab → **Edit routes**
5. Add route:
   - **Destination**: `0.0.0.0/0`
   - **Target**: NAT Gateway (`production-nat-gateway`)
6. **Subnet Associations** tab → **Edit subnet associations**
7. Select: `private-subnet-az1` and `private-subnet-az2`
8. Click **Save**

### Step 7: Create DB Route Table

1. Click **Create route table**
2. Configure:
   - **Name**: `db-route-table`
   - **VPC**: `production-vpc`
3. Click **Create**
4. **Do NOT add any internet route** (local traffic only)
5. **Subnet Associations** tab → **Edit subnet associations**
6. Select: `db-subnet-az1` and `db-subnet-az2`
7. Click **Save**

---

## Phase 4: Security Groups

### Step 8: Create Nginx Jump Server Security Group

1. Navigate to **Security Groups**
2. Click **Create security group**
3. Configure:
   - **Name**: `nginx-jump-server-sg`
   - **Description**: Security group for Nginx jump server and reverse proxy
   - **VPC**: `production-vpc`

**Inbound Rules:**
- Type: HTTPS, Port: 443, Source: `0.0.0.0/0` (Internet traffic)
- Type: SSH, Port: 22, Source: `YOUR_IP/32` (Your IP for SSH access)

**Outbound Rules:**
- Type: Custom TCP, Port: 8080, Destination: `app-server-sg` (to be created)
- Type: SSH, Port: 22, Destination: `app-server-sg`
- Type: HTTPS, Port: 443, Destination: `0.0.0.0/0`

### Step 9: Create App Server Security Group

1. Click **Create security group**
2. Configure:
   - **Name**: `app-server-sg`
   - **Description**: Security group for application servers
   - **VPC**: `production-vpc`

**Inbound Rules:**
- Type: Custom TCP, Port: 8080, Source: `nginx-jump-server-sg`
- Type: SSH, Port: 22, Source: `nginx-jump-server-sg`

**Outbound Rules:**
- Type: PostgreSQL, Port: 5432, Destination: `database-sg` (to be created)
- Type: HTTPS, Port: 443, Destination: `0.0.0.0/0` (for updates via NAT)

### Step 10: Create Database Security Group

1. Click **Create security group**
2. Configure:
   - **Name**: `database-sg`
   - **Description**: Security group for database servers
   - **VPC**: `production-vpc`

**Inbound Rules:**
- Type: PostgreSQL, Port: 5432, Source: `app-server-sg`

**Outbound Rules:**
- **Remove all outbound rules** (database should not initiate outbound connections)

---

## Phase 5: VPC Endpoints

### Step 11: Create S3 Gateway Endpoint

1. Navigate to **Endpoints**
2. Click **Create endpoint**
3. Configure:
   - **Name**: `s3-gateway-endpoint`
   - **Service category**: AWS services
   - **Service**: `com.amazonaws.ap-south-1.s3` (Type: Gateway)
   - **VPC**: `production-vpc`
   - **Route tables**: Select `private-route-table`
4. **Policy**: Full access (or customize as needed)
5. Click **Create endpoint**

---

## Phase 6: VPC Flow Logs

### Step 12: Enable VPC Flow Logs

1. Navigate to **Your VPCs**
2. Select `production-vpc`
3. **Flow logs** tab → **Create flow log**
4. Configure:
   - **Name**: `production-vpc-flow-logs`
   - **Filter**: All (captures accepted and rejected traffic)
   - **Destination**: Send to CloudWatch Logs
   - **Destination log group**: Create new → `vpc-flow-logs`
   - **IAM role**: Create new role or use existing
5. Click **Create flow log**

---

## Phase 7: Deploy Resources

### Step 13: Launch Nginx Jump Server

1. Navigate to **EC2** → **Launch Instance**
2. Configure:
   - **Name**: `nginx-jump-server`
   - **AMI**: Ubuntu Server 22.04 LTS
   - **Instance type**: `t3.micro`
   - **Key pair**: Create or select existing
   - **Network settings**:
     - VPC: `production-vpc`
     - Subnet: `public-subnet-az1`
     - Auto-assign public IP: **Enable**
     - Security group: `nginx-jump-server-sg`
3. Click **Launch instance**

**Post-launch configuration:**
```bash
# SSH into the instance
ssh -i your-key.pem ubuntu@<public-ip>

# Install Nginx
sudo apt update
sudo apt install nginx -y

# Configure as reverse proxy (edit /etc/nginx/sites-available/default)
# Add upstream configuration for app servers
```

### Step 14: Launch App Servers

1. Navigate to **EC2** → **Launch Instance**
2. Configure:
   - **Name**: `app-server-az1`
   - **AMI**: Ubuntu Server 22.04 LTS
   - **Instance type**: `t3.small`
   - **Key pair**: Same as Nginx server
   - **Network settings**:
     - VPC: `production-vpc`
     - Subnet: `private-subnet-az1`
     - Auto-assign public IP: **Disable**
     - Security group: `app-server-sg`
3. Click **Launch instance**
4. Repeat for `app-server-az2` in `private-subnet-az2`

### Step 15: Create RDS Database

1. Navigate to **RDS** → **Create database**
2. Configure:
   - **Engine**: PostgreSQL
   - **Template**: Production
   - **DB instance identifier**: `production-db`
   - **Master username**: `admin`
   - **Master password**: (set strong password)
   - **DB instance class**: `db.t3.micro`
   - **Storage**: 20 GB gp3
   - **Multi-AZ deployment**: **Enable**
   - **VPC**: `production-vpc`
   - **Subnet group**: Create new DB subnet group
     - Subnets: `db-subnet-az1`, `db-subnet-az2`
   - **Public access**: **No**
   - **VPC security group**: `database-sg`
3. Click **Create database**

---

## Phase 8: Testing and Verification

### Step 16: Test Connectivity

**Test 1: Internet to Nginx**
```bash
curl https://<nginx-public-ip>
```

**Test 2: SSH Jump to App Server**
```bash
# From your local machine
ssh -i your-key.pem ubuntu@<nginx-public-ip>

# From Nginx server
ssh ubuntu@<app-server-private-ip>
```

**Test 3: App Server Internet Access**
```bash
# SSH into app server via jump server
curl https://www.google.com
# Should work via NAT Gateway
```

**Test 4: Database Connectivity**
```bash
# From app server
psql -h <rds-endpoint> -U admin -d postgres
```

**Test 5: S3 Access via VPC Endpoint**
```bash
# From app server
aws s3 ls
# Traffic should go through VPC endpoint (check Flow Logs)
```

### Step 17: Review VPC Flow Logs

1. Navigate to **CloudWatch** → **Log groups**
2. Select `vpc-flow-logs`
3. View log streams to analyze traffic patterns

---

## Cost Optimization Tips

1. **Use S3 VPC Endpoint** - Reduces NAT Gateway data transfer costs
2. **Right-size instances** - Start with t3.micro and scale as needed
3. **Reserved Instances** - For predictable workloads (1-3 year commitment)
4. **Spot Instances** - For non-critical app servers (up to 90% savings)
5. **NAT Instance alternative** - Consider NAT instance for low-traffic scenarios
6. **Flow Logs filtering** - Capture only rejected traffic to reduce storage costs

---

## Troubleshooting

### Issue: Cannot SSH to Nginx server
- Check security group allows SSH from your IP
- Verify Nginx server has public IP
- Check route table has IGW route

### Issue: App server cannot access internet
- Verify NAT Gateway is in public subnet
- Check private route table has NAT Gateway route
- Ensure NAT Gateway has Elastic IP

### Issue: Cannot connect to database
- Verify database security group allows traffic from app server SG
- Check database is in DB subnet
- Confirm database endpoint is correct

### Issue: S3 access going through NAT instead of endpoint
- Verify S3 endpoint is associated with private route table
- Check route table has S3 prefix list route
- Review VPC Flow Logs to confirm traffic path

---

## Next Steps

1. **Configure Nginx** as reverse proxy for app servers
2. **Set up Auto Scaling** for app servers
3. **Implement monitoring** with CloudWatch alarms
4. **Add WAF** (Web Application Firewall) for additional security
5. **Configure backups** for RDS and critical data
6. **Implement CI/CD** pipeline for deployments
7. **Add CloudFront** for global content delivery

---

## Security Best Practices

- ✅ Rotate SSH keys regularly
- ✅ Enable MFA for AWS Console access
- ✅ Use IAM roles instead of access keys on EC2
- ✅ Enable encryption at rest for RDS and EBS
- ✅ Implement least privilege IAM policies
- ✅ Regular security audits using AWS Security Hub
- ✅ Enable AWS Config for compliance monitoring

---

**Implementation Time:** Approximately 2-3 hours for complete setup

**Difficulty Level:** Intermediate

**Last Updated:** February 2026
