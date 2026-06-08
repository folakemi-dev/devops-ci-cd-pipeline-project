# DevOps CI/CD Pipeline Project

End-to-end CI/CD project for building a Java web application and deploying it to Apache Tomcat using Jenkins, Maven, Terraform-provisioned AWS infrastructure, SonarQube, and Nexus.

## What This Project Demonstrates

- Provisioning AWS EC2 infrastructure with Terraform.
- Separating Jenkins, Tomcat, SonarQube, and Nexus servers with dedicated security groups.
- Building a Java WAR application with Maven.
- Archiving build artifacts in Jenkins.
- Deploying to Tomcat through Jenkins credentials.
- Preparing the workflow for quality scanning and artifact repository integration.

## Architecture

```text
Developer push
      |
      v
GitHub repository
      |
      v
Jenkins pipeline
      |
      +-- Maven build
      +-- Artifact archive
      +-- Tomcat deploy
      |
      v
AWS EC2 infrastructure
      |
      +-- Jenkins server
      +-- Tomcat server
      +-- SonarQube server
      +-- Nexus server
```

## Tech Stack

| Area | Tools |
|---|---|
| Infrastructure | Terraform, AWS EC2, Security Groups |
| CI/CD | Jenkins Pipeline-as-Code |
| Build | Maven, Java WAR packaging |
| Deployment | Apache Tomcat Manager |
| Quality and artifacts | SonarQube, Nexus Repository |
| Credentials | Jenkins credential binding |

## Repository Structure

```text
.
|-- app/
|   |-- pom.xml
|   `-- src/
|-- terraform/
|   |-- main.tf
|   |-- variables.tf
|   |-- outputs.tf
|   |-- provider.tf
|   `-- terraform.tfvars.example
|-- Jenkinsfile
|-- .gitignore
`-- README.md
```

## Terraform Setup

Create a local variables file:

```bash
cp terraform/terraform.tfvars.example terraform/terraform.tfvars
```

Update:

```hcl
key_name       = "your-ec2-keypair-name"
allowed_ssh_ip = "203.0.113.10/32"
```

Provision infrastructure:

```bash
cd terraform
terraform init
terraform plan
terraform apply
```

Destroy resources after testing:

```bash
terraform destroy
```

## Jenkins Pipeline

The `Jenkinsfile` includes these stages:

1. Checkout
2. Build
3. Archive Artifact
4. Deploy to Tomcat

The Tomcat credentials are loaded through Jenkins credential binding:

```text
credentialsId: tomcat-creds
```

Before running the pipeline, update:

```groovy
TOMCAT_HOST = 'REPLACE_WITH_TOMCAT_PRIVATE_IP'
```

## Recruiter Notes

This project shows the building blocks of a traditional enterprise CI/CD workflow: infrastructure provisioning, Jenkins automation, Maven build output, secured deployment credentials, and service separation for Jenkins, Tomcat, SonarQube, and Nexus.
