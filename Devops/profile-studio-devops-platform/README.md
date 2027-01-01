# 🚀 Profile Studio DevOps Platform

> **A practical DevOps project demonstrating application CI/CD, Docker container deployment, container image management with GitHub Container Registry (GHCR), Infrastructure as Code, and GitHub Actions authentication using OIDC.**

This project extends the existing **Profile Studio** web application with automated DevOps workflows. It is being developed inside the `security-portfolio` GitHub repository.

The project uses **Floci**, a local AWS emulator, to practise AWS-style services and infrastructure workflows without deploying resources to a real AWS account.

The application deployment is designed to run locally using Docker Compose and a self-hosted GitHub Actions runner. GitHub Container Registry (GHCR) is used to store and manage published application images.

---

## 🎯 Project Objectives

## 🧱 Current Application

Profile Studio is an existing web application that is already containerised and can be run locally with Docker Compose.

The application currently uses:

- **Frontend:** Existing Profile Studio frontend.
- **Backend:** Node.js / Express.
- **Database:** MongoDB.
- **Containerisation:** Docker and Docker Compose.
- **Persistent database storage:** Existing Docker volume.

The existing application remains in its current directory. This project adds DevOps automation around it rather than rebuilding the application from scratch.

## 🗺️ Planned Architecture

### 1. Application CI/CD and deployment

The application pipeline automates validation, Docker image creation, publishing, and deployment.

```text
Developer changes application code
              |
              v
         Push to GitHub
              |
              v
        GitHub Actions
              |
              v
      Self-hosted Runner
              |
              v
       Install dependencies
              |
              v
       Validate application
              |
              v
       Build Docker image
              |
              v
       Tag Docker image
              |
              v
       Log in to GHCR
              |
              v
       Push image to GHCR
              |
              v
       Pull published image
              |
              v
       Docker Compose deployment
              |
              v
        Profile Studio
         localhost:3000
```

## 📸 Application CI/CD Screenshots

The application CI/CD implementation is documented in two stages: local Docker CI/CD and registry-based CI/CD using GitHub Container Registry (GHCR).

### Part A: Local Docker CI/CD

This stage demonstrates how GitHub Actions automates application validation, Docker image building, and local deployment using a self-hosted runner, without relying on a container registry.

#### 1. Successful local CI/CD workflow

The GitHub Actions workflow executes the application validation, Docker image build, and Docker Compose deployment stages.

![Successful local CI/CD workflow](./screenshots/local-ci-cd-workflow.png)

#### 2. Locally built Docker image

The workflow builds the Profile Studio Docker image locally and tags it as `profile-studio:ci`.

![Locally built Profile Studio Docker image](./screenshots/local-docker-image.png)

#### 3. Running containers and deployed application

Docker Compose runs the backend and MongoDB containers. The application is accessible locally at `http://localhost:3000`.

![Running Profile Studio Docker containers](./screenshots/local-docker-containers.png)

![Profile Studio running locally](./screenshots/local-profile-studio-running.png)

### Part B: CI/CD with GitHub Container Registry (GHCR)

This stage extends the local CI/CD pipeline by introducing GHCR as a container image registry. The application image is published to GHCR, retrieved during deployment, and used to recreate the backend container.

#### 4. Published GHCR package and image versions

The Profile Studio Docker image is published to GitHub Container Registry. Commit-based tags identify individual image versions, while the `latest` tag points to the most recently published image.

![Profile Studio GHCR package](./screenshots/ghcr-package.png)

![Published GHCR image versions](./screenshots/ghcr-image-versions.png)

#### 5. Successful GHCR publishing workflow

The GitHub Actions workflow authenticates to GHCR, tags the locally built image, and pushes the image to the registry.

![Successful GHCR publishing workflow](./screenshots/ghcr-publishing-workflow.png)

#### 6. Pulling the published image from GHCR

The deployment environment retrieves the published Profile Studio image from GHCR using its registry reference and version tag.

![Profile Studio image pulled from GHCR](./screenshots/ghcr-image-pull.png)

#### 7. Deployment using the GHCR image

Docker Compose uses the retrieved GHCR image to recreate the backend container. The running container uses the published image rather than the original local-only `profile-studio:ci` image.

![Profile Studio deployed using GHCR image](./screenshots/ghcr-image-deployment.png)

#### 8. Profile Studio after GHCR-based deployment

The application is accessible locally after deployment using the image retrieved from GitHub Container Registry.

![Profile Studio running after GHCR deployment](./screenshots/ghcr-profile-studio-running.png)


### 2. Infrastructure CI/CD

Infrastructure automation is a related but separate workflow.

```text
Terraform configuration change
              |
              v
         Push to GitHub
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

> **Important:** Terraform is not required for every application change. For example, changing a button can trigger the application CI/CD pipeline without running Terraform. Terraform is used when infrastructure needs to be created or changed.

## 🐳 Docker Image Management and GHCR

The application pipeline uses Docker to build an image from the existing Profile Studio Dockerfile.

The image is tagged and published to GitHub Container Registry.

**The intended image lifecycle is:**

1. GitHub Actions checks out the repository.
2. The runner installs dependencies and validates the application.
3. Docker builds the application image.
4. The image receives a GHCR tag.
5. GitHub Actions authenticates to GHCR.
6. The image is pushed to GHCR.
7. The deployment step pulls the published image.
8. Docker Compose uses the pulled image to recreate the backend container.

GHCR stores the published Docker images separately from the GitHub source-code repository.

The project will use a unique commit-based image tag to identify individual builds, alongside a `latest` tag that points to the most recently published image.

This provides a way to identify image versions and supports future rollback demonstrations.

**Registry:** `ghcr.io`

**Planned image naming convention:**

```text
ghcr.io/veiled-coder2/profile-studio:<commit-sha>
ghcr.io/veiled-coder2/profile-studio:latest
```

## 🔐 GitHub Actions OIDC and IAM

The project is configuring a GitHub OIDC identity provider and an IAM role so that GitHub Actions can request temporary credentials rather than relying on long-lived AWS access keys.

### OIDC provider

| Setting | Configured value |
|---|---|
| Identity provider URL | `https://token.actions.githubusercontent.com` |
| Audience / client ID | `sts.amazonaws.com` |
| Simulated Floci account ID | `000000000000` |

### IAM role

| Setting | Configured value |
|---|---|
| Role name | `GitHubActionsTerraformRole` |
| Trusted repository | `veiled-coder2/security-portfolio` |
| Trusted branch | `master` |
| Trusted action | `sts:AssumeRoleWithWebIdentity` |

The role's **trust policy** defines who is allowed to assume the role. The role's **permissions policy** defines what the role is allowed to do after it has been assumed.

> ⚠️ **Compatibility note:** Floci is an emulator, not the AWS cloud service. Support for individual AWS APIs and external OIDC token validation can differ from real AWS. The OIDC and STS flow must be tested against the exact Floci version before claiming that the full GitHub-to-STS exchange works.

## 🏗️ Terraform Infrastructure Automation

Terraform is used to define and manage the infrastructure required by the project.

The infrastructure workflow is separate from the application workflow.

The planned Terraform configuration will provision an S3 bucket in Floci for MongoDB backup files.

The intended infrastructure workflow includes:

- Terraform configuration and provider setup.
- Terraform formatting and validation.
- Terraform plan.
- GitHub Actions authentication using OIDC, where supported by the emulator.
- Terraform apply against Floci.
- Verification of the provisioned S3 bucket.

The Terraform workflow will only need to run when infrastructure configuration changes or when infrastructure needs to be managed.

## 🗄️ Planned S3 Backup Integration

The planned storage design keeps MongoDB as the application's primary database and uses an S3 bucket as a secondary destination for database backup files.

```text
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

1. MongoDB continues to store the application's live profile records.
2. A backup process exports MongoDB data.
3. The backup file is uploaded to the S3 bucket in Floci.
4. The bucket is provisioned and managed through Terraform.
5. IAM permissions are limited to the S3 operations required by the backup process.

The S3 bucket is intended for backup files; it is not a replacement for MongoDB and does not automatically back up the database merely by existing.

## 📁 Repository Structure

The project lives inside the existing `security-portfolio` repository.

```text
security-portfolio/
│
├── .github/
│   └── workflows/
│       ├── application-ci-cd.yml
│       └── terraform-ci-cd.yml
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
│       ├── terraform/
│       ├── scripts/
│       ├── docker/
│       ├── screenshots/
│       └── README.md
│
└── Network-Incident-Reports/
    └── ddos/
```

The GitHub Actions workflow directory must remain at the repository root under `.github/workflows/`.

The application workflow references the existing application directory when building the Docker image. The Terraform workflow manages infrastructure separately.

## 📸 Project Screenshots

### 1. Floci running locally

*Show the Floci backend and its UI/dashboard running.*

![Floci backend dashboard screenshot](./screenshots/floci_backend.png)

![Floci UI dashboard screenshot](./screenshots/floci_ui_running.png)

### 2. GitHub OIDC identity provider

*Show the GitHub Actions OIDC provider registered in Floci.*

![OIDC provider screenshot](./screenshots/github_oidc_provider.png)

### 3. IAM role and trust policy

*Show the `GitHubActionsTerraformRole` and its trust relationship.*

![IAM role trust policy screenshot CLI](./screenshots/trust_policy_cli.png)

![IAM role trust policy screenshot UI](./screenshots/trust_policy_ui.png)

### 4. IAM permissions policy-role attachment

![IAM permissions policy screenshot](./screenshots/policy-role-attachment.png)

### 5. GitHub Actions workflow

*Show the successful application CI/CD workflow execution.*

![GitHub Actions workflow screenshot](./screenshots/github-actions-workflow.png)

### 6. Local Docker image build

*Show the Profile Studio Docker image built locally by the GitHub Actions runner.*

![Local Docker image build](./screenshots/local-docker-image.png)

### 7. Local Docker containers

*Show the running Profile Studio backend and MongoDB containers.*

![Local Docker containers](./screenshots/local-docker-containers.png)

### 8. GHCR package

*Show the Profile Studio package published to GitHub Container Registry.*

![GHCR package](./screenshots/ghcr-package.png)

### 9. GHCR image versions

*Show the published image tags, including the commit-based tag and latest tag.*

![GHCR image versions](./screenshots/ghcr-image-versions.png)

### 10. GHCR publishing workflow

*Show the GitHub Actions workflow successfully building and publishing the image to GHCR.*

![GHCR publishing workflow](./screenshots/ghcr-publishing-workflow.png)

### 11. Application deployment

*Show the updated Profile Studio application after a successful deployment using the published image.*

![Profile Studio deployment screenshot](./screenshots/profile-studio-deployment.png)

### 12. GHCR image deployment

*Show the deployment using the image pulled from GHCR.*

![GHCR image deployment](./screenshots/ghcr-image-deployment.png)

### 13. Terraform-managed S3 bucket

![Floci S3 bucket screenshot](./screenshots/floci-s3-bucket.png)

### Existing Kubernetes screenshot

*Previously captured Kubernetes deployment screenshot retained for reference. Kubernetes is not part of the current Profile Studio project scope.*

![Kubernetes deployment screenshot](./screenshots/kubernetes-deployment.png)

## 🛣️ Implementation Roadmap

### Application CI/CD and GHCR

- [x] Existing Profile Studio application created and containerised.
- [x] Local Docker Compose application setup.
- [x] Configure GitHub Actions application workflow.
- [x] Install application dependencies in the workflow.
- [x] Validate JavaScript syntax.
- [x] Validate Docker Compose configuration.
- [x] Build the application Docker image in the workflow.
- [ ] Verify successful automated local deployment.
- [ ] Configure authentication to GHCR.
- [ ] Tag application images for GHCR.
- [ ] Push application images to GHCR.
- [ ] Pull published images from GHCR.
- [ ] Deploy using the pulled GHCR image.
- [ ] Verify the application after deployment.
- [ ] Document image versioning and rollback considerations.

### Infrastructure CI/CD

- [x] Local Floci emulator configured.
- [x] GitHub OIDC provider created in Floci.
- [x] IAM role created with a repository/branch trust policy.
- [x] Create and attach the role's permissions policy.
- [ ] Verify IAM resources through the AWS CLI.
- [ ] Confirm the supported OIDC/STS authentication flow in Floci.
- [ ] Create Terraform configuration for the S3 backup bucket.
- [ ] Configure Terraform GitHub Actions workflow.
- [ ] Run Terraform validation and plan.
- [ ] Provision and verify the S3 bucket through Terraform.

### MongoDB Backup Integration

- [ ] Implement MongoDB backup/export.
- [ ] Configure S3 upload to the Floci bucket.
- [ ] Configure and verify required IAM permissions.
- [ ] Test backup storage and retrieval.
- [ ] Document the backup process and limitations.

### Documentation

- [ ] Capture screenshots of successful Docker and GHCR stages.
- [ ] Capture screenshots of Terraform infrastructure automation.
- [ ] Document test results, limitations, and lessons learned.

## ⚠️ Notes and Scope

- Floci is used to simulate AWS services locally; resources created in Floci are not real AWS resources.
- A successful Terraform apply against Floci demonstrates the emulator workflow, not a production AWS deployment.
- The application pipeline and infrastructure pipeline have different responsibilities and may run independently.
- The self-hosted runner executes the workflow, while Docker Desktop provides the local Docker engine.
- GHCR stores Docker images; it does not host the running Profile Studio application.
- The local application remains accessible at `localhost:3000` while its containers and Docker engine are running.
- Replacing the backend container does not require deleting the MongoDB data volume.
- The Docker Compose deployment can reuse a stable host port when replacing a container, provided the port mapping is reapplied and available.
- The S3 backup integration will require application or backup-script changes; creating a bucket alone does not create backups.

## 📚 Learning Outcomes

By completing this project, I aim to demonstrate practical understanding of:

- CI/CD pipeline design and automation.
- GitHub Actions workflow configuration.
- Self-hosted GitHub Actions runners.
- Docker image builds, tags, and version management.
- Docker container replacement and deployment.
- GitHub Container Registry and image publishing.
- Pulling and deploying published container images.
- Docker Compose application deployment.
- OIDC-based workload identity federation.
- IAM trust policies and permissions policies.
- STS temporary credentials and role assumption.
- Terraform infrastructure provisioning.
- S3 object storage and database backup workflows.
- Local AWS service emulation and its limitations.

---

**Project status:** 🚧 In progress — the application CI/CD workflow has been developed to build and deploy the local application. The next stages are verifying the deployment end to end, integrating GHCR publishing and image retrieval, and completing the separate Terraform infrastructure workflow.