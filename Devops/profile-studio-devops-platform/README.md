# 🚀 Profile Studio DevOps Platform

> **A practical DevOps project demonstrating application CI/CD,
> container deployment, Infrastructure as Code, and GitHub Actions
> authentication using OIDC.**

This project extends the existing **Profile Studio** web application
with an automated DevOps workflow. It is being developed inside the
`security-portfolio` GitHub repository.

The project uses **Floci**, a local AWS emulator, to practise AWS-style
services and infrastructure workflows without deploying resources to a
real AWS account.

------------------------------------------------------------------------

## 🎯 Project Objectives

-   🔄 Build an automated CI/CD pipeline with GitHub Actions.
-   🐳 Build and deploy the existing Profile Studio application using
    Docker.
-   📦 Learn how container images and containers are updated during
    application releases.
-   ☸️ Extend the deployment to Kubernetes and practise stable
    application access through a Kubernetes Service.
-   🏗️ Use Terraform to define and manage infrastructure.
-   🔐 Configure GitHub Actions authentication using OpenID Connect
    (OIDC), IAM roles, and AWS STS.
-   ☁️ Use Floci to simulate AWS services locally.
-   🗄️ Provision an S3 bucket for storing MongoDB backup files.

## 🧱 Current Application

Profile Studio is an existing web application that is already
containerised and can be run locally with Docker Compose.

The application currently uses:

-   **Frontend:** Existing Profile Studio frontend.
-   **Backend:** Node.js / Express.
-   **Database:** MongoDB.
-   **Containerisation:** Docker and Docker Compose.
-   **Persistent database storage:** Existing Docker volume.

The existing application remains in its current directory. This project
adds the DevOps automation around it rather than rebuilding the
application from scratch.

## 🗺️ Planned Architecture

``` text
Developer changes application code
              |
              v
       Push to GitHub
              |
              v
       GitHub Actions
              |
       Build and test
              |
       Build Docker image
              |
       Deploy updated application
              |
              v
       Profile Studio
```

Infrastructure automation is a related but separate workflow:

``` text
Terraform configuration change
              |
              v
       GitHub Actions
              |
              v
 GitHub OIDC identity token
              |
              v
       AWS STS role assumption
              |
              v
      Temporary credentials
              |
              v
          Terraform
              |
              v
       Floci AWS emulator
              |
              v
       Simulated S3 bucket
```

> **Important:** Terraform is not required for every application change.
> For example, changing a button can trigger the application CI/CD
> pipeline without running Terraform. Terraform is used when
> infrastructure needs to be created or changed.

## 🔐 GitHub Actions OIDC and IAM

The project is configuring a GitHub OIDC identity provider and an IAM
role so that GitHub Actions can request temporary credentials rather
than relying on long-lived AWS access keys.

### OIDC provider

  -----------------------------------------------------------------------------------
  Setting                             Configured value
  ----------------------------------- -----------------------------------------------
  Identity provider URL               `https://token.actions.githubusercontent.com`

  Audience / client ID                `sts.amazonaws.com`

  Simulated Floci account ID          `000000000000`
  -----------------------------------------------------------------------------------

### IAM role

  Setting              Configured value
  -------------------- ------------------------------------
  Role name            `GitHubActionsTerraformRole`
  Trusted repository   `veiled-coder2/security-portfolio`
  Trusted branch       `master`
  Trusted action       `sts:AssumeRoleWithWebIdentity`

The role's **trust policy** defines who is allowed to assume the role.
The role's **permissions policy** defines what the role is allowed to do
after it has been assumed.

### Current IAM progress

-   [x] Configure the local Floci AWS emulator.
-   [x] Create the GitHub Actions OIDC provider in Floci.
-   [x] Create the `GitHubActionsTerraformRole` role.
-   [x] Configure the role trust policy for the repository and `master`
    branch.
-   [ ] Create a least-privilege permissions policy for the resources
    the project will manage.
-   [ ] Attach the permissions policy to `GitHubActionsTerraformRole`.
-   [ ] Verify the role and policy using AWS CLI commands against Floci.
-   [ ] Test whether the Floci version in use supports the intended
    GitHub OIDC token exchange end to end.

> ⚠️ **Compatibility note:** Floci is an emulator, not the AWS cloud
> service. Support for individual AWS APIs and external OIDC token
> validation can differ from real AWS. The OIDC and STS flow must be
> tested against the exact Floci version before claiming that the full
> GitHub-to-STS exchange works.

## 🗄️ Planned S3 Backup Integration

The planned storage design keeps MongoDB as the application's primary
database and uses an S3 bucket as a secondary destination for database
backup files.

``` text
Profile Studio
      |
      v
   MongoDB
      |
      | Database backup/export
      v
 S3 bucket in Floci
```

The intended workflow is:

1.  MongoDB continues to store the application's live profile records.
2.  A backup process exports MongoDB data.
3.  The backup file is uploaded to the S3 bucket in Floci.
4.  The bucket is provisioned and managed through Terraform.
5.  IAM permissions are limited to the S3 operations required by the
    backup process.

The S3 bucket is intended for backup files; it is not a replacement for
MongoDB and does not automatically back up the database merely by
existing.

## 🧰 Technology Stack

  Area                                Technology
  ----------------------------------- ---------------------
  Source control                      Git and GitHub
  CI/CD                               GitHub Actions
  Application containers              Docker
  Local application orchestration     Docker Compose
  Container orchestration (planned)   Kubernetes
  Infrastructure as Code              Terraform
  AWS service simulation              Floci
  Identity federation                 GitHub Actions OIDC
  Temporary credentials               AWS STS
  Access control                      IAM
  Object storage (simulated)          S3

## 📁 Repository Structure

The project lives inside the existing `security-portfolio` repository.

``` text
security-portfolio/
│
├── .github/
│   └── workflows/
│       └── profile-studio-cicd.yml
│
├── Cloud Projects/
│   └── AWS/
│
├── cybersecurity-labs/
│
├── Devops/
│   ├── profile-studio/
│   │   └── # Existing Profile Studio application
│   │
│   └── profile-studio-devops-platform/
│       ├── docker/
│       ├── kubernetes/
│       ├── terraform/
│       ├── scripts/
│       └── README.md
│
└── Network-Incident-Reports/
    └── ddos/
```

The GitHub Actions workflow directory must remain at the repository root
under `.github/workflows/`. The workflow can reference the existing
application directory when building the Docker image.

## 📸 Project Screenshots

Add screenshots as the project progresses. Replace each placeholder with
a relative path to the screenshot committed to this repository.

### 1. Floci running locally

*Show the Floci backend and its UI/dashboard running.*

![Floci dashboard screenshot](./screenshots/floci-dashboard.png)

### 2. GitHub OIDC identity provider

*Show the GitHub Actions OIDC provider registered in Floci.*

![OIDC provider screenshot](./screenshots/oidc-provider.png)

### 3. IAM role and trust policy

*Show the `GitHubActionsTerraformRole` and its trust relationship.*

![IAM role trust policy
screenshot](./screenshots/iam-role-trust-policy.png)

### 4. IAM permissions policy

*Add this screenshot after creating and attaching the role's permissions
policy.*

![IAM permissions policy
screenshot](./screenshots/iam-permissions-policy.png)

### 5. GitHub Actions workflow

*Add a screenshot of a successful workflow run.*

![GitHub Actions workflow
screenshot](./screenshots/github-actions-workflow.png)

### 6. Terraform-managed S3 bucket

*Add a screenshot showing the S3 bucket created in Floci through
Terraform.*

![Floci S3 bucket screenshot](./screenshots/floci-s3-bucket.png)

### 7. Application deployment

*Add screenshots showing the updated Profile Studio application after a
successful deployment.*

![Profile Studio deployment
screenshot](./screenshots/profile-studio-deployment.png)

### 8. Kubernetes deployment and Service

*Add screenshots of the Kubernetes Deployment, Pods, and stable Service
endpoint when this stage is implemented.*

![Kubernetes deployment
screenshot](./screenshots/kubernetes-deployment.png)

> 📌 Create a `screenshots/` directory inside this project folder and
> place your image files there. The image paths above are placeholders
> until you add the actual screenshots.

## 🛣️ Implementation Roadmap

-   [x] Existing Profile Studio application created and containerised.
-   [x] Local Floci emulator configured.
-   [x] GitHub OIDC provider created in Floci.
-   [x] IAM role created with a repository/branch trust policy.
-   [ ] Create and attach the role's permissions policy.
-   [ ] Verify IAM resources through the AWS CLI.
-   [ ] Confirm the supported OIDC/STS authentication flow in Floci.
-   [ ] Create Terraform configuration for the S3 backup bucket.
-   [ ] Configure and test the GitHub Actions application CI/CD
    workflow.
-   [ ] Build and deploy updated Docker images.
-   [ ] Implement MongoDB backup and S3 upload.
-   [ ] Add Kubernetes Deployment and Service manifests.
-   [ ] Automate Kubernetes deployment through GitHub Actions.
-   [ ] Document test results, limitations, and lessons learned.

## ⚠️ Notes and Scope

-   Floci is used to simulate AWS services locally; resources created in
    Floci are not real AWS resources.
-   A successful Terraform apply against Floci demonstrates the emulator
    workflow, not a production AWS deployment.
-   The application pipeline and infrastructure pipeline have different
    responsibilities and may run independently.
-   The Docker Compose deployment can reuse a stable host port when
    replacing a container, provided the port mapping is reapplied and
    available.
-   Kubernetes is a later project stage for practising rolling updates,
    workload management, and stable Service networking.
-   The S3 backup integration will require application or backup-script
    changes; creating a bucket alone does not create backups.

## 📚 Learning Outcomes

By completing this project, I aim to demonstrate practical understanding
of:

-   CI/CD pipeline design and automation.
-   Docker image builds and container replacement.
-   GitHub Actions workflow configuration.
-   OIDC-based workload identity federation.
-   IAM trust policies and permissions policies.
-   STS temporary credentials and role assumption.
-   Terraform infrastructure provisioning.
-   S3 object storage and database backup workflows.
-   Kubernetes Deployments, Pods, Services, and rolling updates.
-   Local AWS service emulation and its limitations.

------------------------------------------------------------------------

**Project status:** 🚧 In progress --- currently working on the IAM
permissions policy for `GitHubActionsTerraformRole`.
