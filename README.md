# ☁️ Infrastructure AWS avec Terraform - IaC Multi-Environnements

> Infrastructure as Code (IaC) pour déploiement automatisé d'applications sur AWS avec Terraform, CI/CD GitHub Actions et gestion multi-environnements (dev/staging/prod).

[![Terraform](https://img.shields.io/badge/Terraform-1.6+-purple.svg)](https://www.terraform.io/)
[![AWS](https://img.shields.io/badge/AWS-Cloud-orange.svg)](https://aws.amazon.com/)
[![CI/CD](https://img.shields.io/badge/CI/CD-GitHub_Actions-blue.svg)](https://github.com/features/actions)

## 🎯 Vue d'ensemble

Ce repository contient l'infrastructure complète AWS définie en **Terraform** pour déployer des applications web scalables avec séparation stricte des environnements. Conçu selon les meilleures pratiques DevOps et cloud-native.

### 💡 Cas d'usage

- Déploiement d'applications web (frontend + backend + database)
- Environnements isolés (dev, staging, production)
- Infrastructure reproductible et versionnable
- Gestion des secrets sécurisée
- CI/CD automatisé avec GitHub Actions

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                       AWS Account                           │
│                                                             │
│  ┌──────────────────┐  ┌──────────────────┐                │
│  │   VPC Production │  │   VPC Staging    │                │
│  │   10.0.0.0/16    │  │   10.1.0.0/16    │                │
│  │                  │  │                  │                │
│  │ ┌──────────────┐ │  │ ┌──────────────┐ │                │
│  │ │ Public       │ │  │ │ Public       │ │                │
│  │ │ Subnet       │ │  │ │ Subnet       │ │                │
│  │ │ ALB + NAT    │ │  │ │ ALB + NAT    │ │                │
│  │ └──────┬───────┘ │  │ └──────┬───────┘ │                │
│  │        │         │  │        │         │                │
│  │ ┌──────▼───────┐ │  │ ┌──────▼───────┐ │                │
│  │ │ Private      │ │  │ │ Private      │ │                │
│  │ │ Subnet       │ │  │ │ Subnet       │ │                │
│  │ │ EC2 + ECS    │ │  │ │ EC2 + ECS    │ │                │
│  │ └──────┬───────┘ │  │ └──────┬───────┘ │                │
│  │        │         │  │        │         │                │
│  │ ┌──────▼───────┐ │  │ ┌──────▼───────┐ │                │
│  │ │ Data         │ │  │ │ Data         │ │                │
│  │ │ Subnet       │ │  │ │ Subnet       │ │                │
│  │ │ RDS          │ │  │ │ RDS          │ │                │
│  │ └──────────────┘ │  │ └──────────────┘ │                │
│  └──────────────────┘  └──────────────────┘                │
│                                                             │
│  ┌──────────────────────────────────────────┐              │
│  │        Shared Resources                  │              │
│  │  • Route53 (DNS)                         │              │
│  │  • CloudFront (CDN)                      │              │
│  │  • S3 (Artifacts, Logs, Backups)         │              │
│  │  • ECR (Docker Registry)                 │              │
│  │  • Secrets Manager                       │              │
│  └──────────────────────────────────────────┘              │
└─────────────────────────────────────────────────────────────┘
```

## ✨ Fonctionnalités

### Infrastructure complète

- **VPC multi-AZ** : Haute disponibilité avec 3 availability zones
- **Compute** : EC2 Auto Scaling Groups + ECS Fargate (optionnel)
- **Load Balancing** : Application Load Balancer avec SSL/TLS
- **Database** : RDS PostgreSQL/MySQL avec backups automatiques
- **Storage** : S3 buckets avec lifecycle policies
- **CDN** : CloudFront pour assets statiques
- **DNS** : Route53 avec health checks
- **Monitoring** : CloudWatch dashboards + alarmes

### Sécurité

- **Network isolation** : VPC avec subnets publics/privés/data
- **Security Groups** : Règles least-privilege
- **IAM** : Roles et policies fine-grained
- **Secrets** : AWS Secrets Manager + Parameter Store
- **Encryption** : At rest (KMS) et in transit (TLS)
- **Compliance** : Config rules pour CIS Benchmark

### DevOps

- **Environments** : Dev, Staging, Production isolés
- **State management** : Remote state S3 + DynamoDB locking
- **CI/CD** : GitHub Actions pour plan/apply automatique
- **Testing** : Terratest pour tests d'infrastructure
- **Cost optimization** : Tagging automatique, budget alerts

## 🛠️ Stack Technique

| Composant | Technologie | Version |
|-----------|-------------|---------|
| **IaC** | Terraform | 1.6+ |
| **Cloud Provider** | AWS | - |
| **CI/CD** | GitHub Actions | - |
| **State Backend** | S3 + DynamoDB | - |
| **Container Registry** | ECR | - |
| **Secrets** | Secrets Manager | - |
| **Monitoring** | CloudWatch | - |

## 📁 Structure du projet

```
.
├── environments/
│   ├── dev/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   ├── outputs.tf
│   │   └── terraform.tfvars
│   ├── staging/
│   │   └── ...
│   └── production/
│       └── ...
├── modules/
│   ├── vpc/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   ├── outputs.tf
│   │   └── README.md
│   ├── compute/
│   ├── database/
│   ├── storage/
│   ├── networking/
│   └── security/
├── scripts/
│   ├── init.sh
│   ├── plan.sh
│   ├── apply.sh
│   └── destroy.sh
├── .github/
│   └── workflows/
│       ├── terraform-plan.yml
│       ├── terraform-apply.yml
│       └── terraform-destroy.yml
├── tests/
│   └── terratest/
├── docs/
│   ├── architecture.md
│   ├── runbook.md
│   └── troubleshooting.md
└── README.md
```

## 🚀 Démarrage rapide

### Prérequis

```bash
# Terraform installé
terraform --version  # >= 1.6.0

# AWS CLI configuré
aws configure
aws sts get-caller-identity

# Variables d'environnement
export AWS_REGION="eu-west-3"
export TF_VAR_environment="dev"
```

### Initialisation

1. **Créer le backend S3 pour le state Terraform**

```bash
./scripts/init-backend.sh
```

Cela créé :
- Bucket S3 : `terraform-state-<account-id>-<region>`
- DynamoDB table : `terraform-locks`
- KMS key pour chiffrement

2. **Initialiser Terraform**

```bash
cd environments/dev
terraform init
```

### Déploiement

```bash
# Planifier les changements
terraform plan -out=tfplan

# Vérifier le plan
terraform show tfplan

# Appliquer
terraform apply tfplan

# Outputs
terraform output
```

## ⚙️ Configuration

### Variables environnement (terraform.tfvars)

```hcl
# environments/production/terraform.tfvars

environment = "production"
aws_region  = "eu-west-3"

# VPC Configuration
vpc_cidr = "10.0.0.0/16"
azs      = ["eu-west-3a", "eu-west-3b", "eu-west-3c"]

# Compute
instance_type    = "t3.medium"
min_size         = 2
max_size         = 10
desired_capacity = 3

# Database
db_instance_class    = "db.t3.medium"
db_allocated_storage = 100
db_engine           = "postgres"
db_engine_version   = "14.10"
multi_az            = true

# Application
app_name    = "quiz-coach-lms"
domain_name = "lms.quizcoach.com"

# Tags
tags = {
  Environment = "production"
  Project     = "Quiz Coach"
  ManagedBy   = "Terraform"
  Owner       = "DevOps Team"
}
```

### Modules réutilisables

#### Module VPC

```hcl
module "vpc" {
  source = "../../modules/vpc"

  environment = var.environment
  vpc_cidr    = var.vpc_cidr
  azs         = var.azs
  
  enable_nat_gateway   = true
  enable_dns_hostnames = true
  enable_dns_support   = true
  
  tags = var.tags
}
```

#### Module Compute (Auto Scaling)

```hcl
module "compute" {
  source = "../../modules/compute"

  environment      = var.environment
  vpc_id          = module.vpc.vpc_id
  private_subnets = module.vpc.private_subnets
  
  instance_type    = var.instance_type
  min_size         = var.min_size
  max_size         = var.max_size
  desired_capacity = var.desired_capacity
  
  ami_id           = data.aws_ami.amazon_linux_2.id
  key_name         = aws_key_pair.deployer.key_name
  security_groups  = [module.security.ec2_sg_id]
  
  user_data = templatefile("${path.module}/user-data.sh", {
    environment = var.environment
    app_name    = var.app_name
  })
  
  tags = var.tags
}
```

## 🔄 CI/CD avec GitHub Actions

### Workflow Terraform Plan (Pull Requests)

```yaml
# .github/workflows/terraform-plan.yml
name: Terraform Plan

on:
  pull_request:
    branches: [main, develop]
    paths:
      - 'environments/**'
      - 'modules/**'

jobs:
  terraform-plan:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        environment: [dev, staging]
    
    steps:
      - uses: actions/checkout@v3
      
      - name: Configure AWS Credentials
        uses: aws-actions/configure-aws-credentials@v3
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: eu-west-3
      
      - name: Setup Terraform
        uses: hashicorp/setup-terraform@v2
        with:
          terraform_version: 1.6.0
      
      - name: Terraform Init
        working-directory: environments/${{ matrix.environment }}
        run: terraform init
      
      - name: Terraform Validate
        working-directory: environments/${{ matrix.environment }}
        run: terraform validate
      
      - name: Terraform Plan
        working-directory: environments/${{ matrix.environment }}
        run: terraform plan -no-color
        
      - name: Comment PR
        uses: actions/github-script@v6
        with:
          script: |
            // Post plan output as PR comment
```

### Workflow Terraform Apply (Merge)

```yaml
# .github/workflows/terraform-apply.yml
name: Terraform Apply

on:
  push:
    branches: [main]
    paths:
      - 'environments/production/**'

jobs:
  terraform-apply:
    runs-on: ubuntu-latest
    environment: production
    
    steps:
      - uses: actions/checkout@v3
      
      - name: Configure AWS
        uses: aws-actions/configure-aws-credentials@v3
        with:
          role-to-assume: ${{ secrets.AWS_ROLE_ARN }}
          aws-region: eu-west-3
      
      - name: Terraform Apply
        working-directory: environments/production
        run: |
          terraform init
          terraform apply -auto-approve
```

## 📊 Monitoring & Alertes

### CloudWatch Dashboards

```hcl
resource "aws_cloudwatch_dashboard" "main" {
  dashboard_name = "${var.environment}-dashboard"
  
  dashboard_body = jsonencode({
    widgets = [
      {
        type = "metric"
        properties = {
          metrics = [
            ["AWS/EC2", "CPUUtilization", { stat = "Average" }],
            ["AWS/ApplicationELB", "TargetResponseTime"],
            ["AWS/RDS", "DatabaseConnections"]
          ]
          period = 300
          region = var.aws_region
          title  = "Infrastructure Metrics"
        }
      }
    ]
  })
}
```

### Alarmes critiques

```hcl
resource "aws_cloudwatch_metric_alarm" "high_cpu" {
  alarm_name          = "${var.environment}-high-cpu"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = 2
  metric_name         = "CPUUtilization"
  namespace           = "AWS/EC2"
  period              = 300
  statistic           = "Average"
  threshold           = 80
  alarm_description   = "CPU > 80% for 10 minutes"
  alarm_actions       = [aws_sns_topic.alerts.arn]
}
```

## 💰 Cost Optimization

### Tagging automatique

```hcl
locals {
  common_tags = {
    Environment = var.environment
    ManagedBy   = "Terraform"
    CostCenter  = "Engineering"
    Project     = var.app_name
    Owner       = var.owner_email
  }
}

resource "aws_instance" "app" {
  tags = merge(
    local.common_tags,
    {
      Name = "${var.environment}-app-server"
    }
  )
}
```

### Budget alerts

```hcl
resource "aws_budgets_budget" "monthly" {
  name              = "${var.environment}-monthly-budget"
  budget_type       = "COST"
  limit_amount      = var.monthly_budget_limit
  limit_unit        = "USD"
  time_period_start = "2024-01-01_00:00"
  time_unit         = "MONTHLY"
  
  notification {
    comparison_operator = "GREATER_THAN"
    threshold           = 80
    threshold_type      = "PERCENTAGE"
    notification_type   = "ACTUAL"
    subscriber_email_addresses = [var.billing_email]
  }
}
```

## 🔒 Sécurité

### Secrets Management

```hcl
# Créer un secret
resource "aws_secretsmanager_secret" "db_password" {
  name = "${var.environment}/database/master-password"
  
  recovery_window_in_days = 7
}

resource "aws_secretsmanager_secret_version" "db_password" {
  secret_id     = aws_secretsmanager_secret.db_password.id
  secret_string = random_password.db_password.result
}

# Utiliser le secret
data "aws_secretsmanager_secret_version" "db_password" {
  secret_id = aws_secretsmanager_secret.db_password.id
}

resource "aws_db_instance" "main" {
  master_password = data.aws_secretsmanager_secret_version.db_password.secret_string
}
```

### Network Security

```hcl
resource "aws_security_group" "alb" {
  name_prefix = "${var.environment}-alb-"
  vpc_id      = module.vpc.vpc_id

  ingress {
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
    description = "HTTPS from internet"
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = [module.vpc.vpc_cidr]
    description = "Allow to VPC only"
  }
}
```

## 🧪 Testing

### Terratest

```go
// tests/terratest/vpc_test.go
package test

import (
    "testing"
    "github.com/gruntwork-io/terratest/modules/terraform"
    "github.com/stretchr/testify/assert"
)

func TestVPCModule(t *testing.T) {
    terraformOptions := &terraform.Options{
        TerraformDir: "../../modules/vpc",
        Vars: map[string]interface{}{
            "environment": "test",
            "vpc_cidr":    "10.99.0.0/16",
        },
    }
    
    defer terraform.Destroy(t, terraformOptions)
    terraform.InitAndApply(t, terraformOptions)
    
    vpcId := terraform.Output(t, terraformOptions, "vpc_id")
    assert.NotEmpty(t, vpcId)
}
```

## 📚 Documentation

- [Architecture Decisions](docs/architecture.md)
- [Runbook opérationnel](docs/runbook.md)
- [Disaster Recovery](docs/disaster-recovery.md)
- [Troubleshooting](docs/troubleshooting.md)

## 🔧 Commandes utiles

```bash
# Formater le code
terraform fmt -recursive

# Valider la configuration
terraform validate

# Lister les resources
terraform state list

# Afficher une resource
terraform state show aws_instance.app

# Importer une resource existante
terraform import aws_instance.app i-1234567890abcdef

# Détruire uniquement une resource
terraform destroy -target=aws_instance.app
```

## 🚨 Troubleshooting

### State lock

```bash
# Si le state est locké
terraform force-unlock <LOCK_ID>
```

### Drift detection

```bash
# Détecter les changements hors Terraform
terraform plan -detailed-exitcode
```

## 🤝 Contribution

1. Fork le projet
2. Créer une branche feature
3. Tester localement avec `terraform plan`
4. Ouvrir une Pull Request
5. CI/CD vérifiera automatiquement

## 📝 Licence

MIT License

## 👤 Auteur

**Abderrahmane ELOUAFI**
- GitHub: [@elouafi-abderrahmane-2002](https://github.com/elouafi-abderrahmane-2002)
- LinkedIn: [abderrahmane-elouafi](https://www.linkedin.com/in/abderrahmane-elouafi-43226736b/)

---

⭐ **Infrastructure as Code = Infrastructure versionnée, testable, reproductible !**
