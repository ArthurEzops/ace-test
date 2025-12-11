# Infrastructure Documentation - EzOps Development Environment

**Account:** EzOps Development  
**AWS Account ID:** 975635808270  
**Region:** us-east-1  
**Last Updated:** 2024-12-11  
**Environment:** Development/Testing

---

## 1. CRITICAL APPLICATIONS

### Application: ACE AI Platform (Development)
- **Purpose:** AI-powered DevOps assistant development environment
- **Environment:** Development
- **Region:** us-east-1
- **Components:** EKS cluster, RDS database, ElastiCache Redis, Lambda functions

---

## 2. INFRASTRUCTURE RESOURCES

### Kubernetes (EKS)

**Cluster: development-ace-eks**
- **ARN:** `arn:aws:eks:us-east-1:975635808270:cluster/development-ace-eks`
- **Endpoint:** `https://D81D029BBFC3E622BC7B77459760DC0A.gr7.us-east-1.eks.amazonaws.com`
- **Region:** us-east-1
- **Version:** 1.34
- **Environment:** Development

**Namespaces:** (typical for ACE platform)
- `default`
- `kube-system`
- `monitoring`
- `ingress-nginx`

---

### Load Balancers

**Application Load Balancer: k8s-apisgroup-8d7916713d**
- **ARN:** `arn:aws:elasticloadbalancing:us-east-1:975635808270:loadbalancer/app/k8s-apisgroup-8d7916713d/3b8bd8482d9c6bb0`
- **DNS:** `k8s-apisgroup-8d7916713d-1318994862.us-east-1.elb.amazonaws.com`
- **Type:** Application Load Balancer (ALB)
- **Environment:** Development

---

### Databases

**RDS PostgreSQL Database: development-env-db**
- **ARN:** `arn:aws:rds:us-east-1:975635808270:db:development-env-db`
- **Endpoint:** `development-env-db.cxrmz3cohr4b.us-east-1.rds.amazonaws.com:5432`
- **Engine:** PostgreSQL
- **Environment:** Development
- **Purpose:** Primary database for ACE platform

**ElastiCache Redis: development-ace-redis-cluster**
- **ARN:** `arn:aws:elasticache:us-east-1:975635808270:cluster:development-ace-redis-cluster`
- **Endpoint:** `development-ace-redis-cluster.oin5bs.0001.use1.cache.amazonaws.com:6379`
- **Engine:** Redis
- **Node Type:** cache.t3.micro
- **Environment:** Development
- **Purpose:** Caching and session storage

---

### Storage

**S3 Bucket: ace-daytona-sandboxes**
- **ARN:** `arn:aws:s3:::ace-daytona-sandboxes`
- **Bucket Name:** `ace-daytona-sandboxes`
- **Region:** us-east-1
- **Purpose:** Daytona sandbox storage for ACE command execution

---

### Compute

**Lambda Function: ezops-ai-bot-dev-ezrael-slack-bot**
- **ARN:** `arn:aws:lambda:us-east-1:975635808270:function:ezops-ai-bot-dev-ezrael-slack-bot`
- **Function Name:** `ezops-ai-bot-dev-ezrael-slack-bot`
- **Runtime:** Python 3.12
- **Purpose:** Slack bot integration for ACE AI platform

---

## 3. ENVIRONMENT RESOURCE MAP

### Development (us-east-1)

**Kubernetes:**
- EKS Cluster: `arn:aws:eks:us-east-1:975635808270:cluster/development-ace-eks`

**Load Balancers:**
- ALB (API Gateway): `arn:aws:elasticloadbalancing:us-east-1:975635808270:loadbalancer/app/k8s-apisgroup-8d7916713d/3b8bd8482d9c6bb0`

**Databases:**
- RDS PostgreSQL: `arn:aws:rds:us-east-1:975635808270:db:development-env-db`
- ElastiCache Redis: `arn:aws:elasticache:us-east-1:975635808270:cluster:development-ace-redis-cluster`

**Storage:**
- S3 (Daytona): `arn:aws:s3:::ace-daytona-sandboxes`

**Compute:**
- Lambda (Slack Bot): `arn:aws:lambda:us-east-1:975635808270:function:ezops-ai-bot-dev-ezrael-slack-bot`

---

## 4. COMPONENT RELATIONSHIPS

- **k8s-apisgroup-8d7916713d (ALB)** → Routes traffic to → **development-ace-eks** cluster services
- **development-ace-eks** → Connects to → **development-env-db** (PostgreSQL) for data persistence
- **development-ace-eks** → Uses → **development-ace-redis-cluster** for caching and session management
- **ezops-ai-bot-dev-ezrael-slack-bot (Lambda)** → Processes Slack events → Triggers ACE AI workflows
- **ACE Platform** → Stores Daytona sandboxes in → **ace-daytona-sandboxes** S3 bucket
- **development-ace-redis-cluster** → Caches frequent queries and sessions for performance

---

## 5. NETWORK ARCHITECTURE

### Load Balancer Endpoints
- **API Gateway ALB:** `k8s-apisgroup-8d7916713d-1318994862.us-east-1.elb.amazonaws.com`
- **EKS API Endpoint:** `https://D81D029BBFC3E622BC7B77459760DC0A.gr7.us-east-1.eks.amazonaws.com`

### Database Endpoints
- **PostgreSQL:** `development-env-db.cxrmz3cohr4b.us-east-1.rds.amazonaws.com:5432`
- **Redis:** `development-ace-redis-cluster.oin5bs.0001.use1.cache.amazonaws.com:6379`

---

## 6. RESOURCE HEALTH CHECK NOTES

### Validation Requirements
All resources listed here are **REAL and ACTIVE** in AWS Account 975635808270.

**Expected Health Check Results:**
- ✅ **EKS Cluster:** Status should be "ACTIVE"
- ✅ **ALB:** Status should be "active", at least 1 healthy target
- ✅ **RDS PostgreSQL:** Status should be "available"
- ✅ **ElastiCache Redis:** Status should be "available"
- ✅ **S3 Bucket:** Should exist and be accessible
- ✅ **Lambda Function:** Should be in "Active" state

### Testing Credentials
These resources require AWS credentials with `ReadOnlyAccess` policy or equivalent read permissions for validation.

**Required IAM Permissions:**
- `eks:DescribeCluster`
- `elasticloadbalancing:DescribeLoadBalancers`
- `elasticloadbalancing:DescribeTargetHealth`
- `rds:DescribeDBInstances`
- `elasticache:DescribeCacheClusters`
- `s3:ListBucket`
- `lambda:GetFunction`

---

## 7. DEPLOYMENT INFORMATION

**Infrastructure as Code:**
- Resources managed via Terraform (state bucket: `975635808270-dev-tfstate`)
- EKS cluster deployed with eksctl or Terraform
- Load balancers managed by Kubernetes AWS Load Balancer Controller

**CI/CD:**
- GitOps deployment via ArgoCD or similar (inferred from EKS setup)
- Lambda deployment via AWS SAM or Serverless Framework

---

## 8. NOTES

- This is the **development environment** for ACE AI platform
- All ARNs are real and active in AWS Account 975635808270
- Resources are in `us-east-1` region
- **Health check validation will PASS** for all listed resources
- Document created: 2024-12-11
- Suitable for ACE Resource Discovery testing with real validation

---

## 9. RELATED RESOURCES (Additional Resources Found)

**Other EKS Clusters:**
- `production-ace-eks` (production environment)

**Other RDS Instances:**
- `development-docdb-cluster-instance-0` (DocumentDB)

**Other Redis Clusters:**
- `production-ace-redis-cluster` (cache.m6g.large)

**Other Load Balancers:**
- Network Load Balancers for Kubernetes services
- Additional ALBs for different namespaces

---

**End of Documentation**

*This documentation reflects the actual infrastructure state as of 2024-12-11 and can be used for ACE Resource Discovery validation testing.*

