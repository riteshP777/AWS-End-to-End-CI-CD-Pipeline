# AWS End-to-End CI/CD Pipeline with CodeCommit, CodeBuild, CodePipeline & CodeDeploy

![AWS](https://img.shields.io/badge/Cloud-AWS-orange)
![CI%2FCD](https://img.shields.io/badge/DevOps-CI%2FCD-blue)
![Deployment](https://img.shields.io/badge/Deployment-Automated-success)

## Project Overview

This project demonstrates an AWS-native CI/CD workflow for deploying a static website to an Amazon EC2 instance running Nginx.

The source code is stored in AWS CodeCommit. AWS CodePipeline orchestrates the workflow, AWS CodeBuild produces the deployment artifact, Amazon S3 stores the pipeline artifact, and AWS CodeDeploy deploys the application files to the EC2 instance. Deployment lifecycle scripts install and start Nginx.

## Architecture

```mermaid
flowchart LR
    Dev[Developer] -->|git push| CC

    subgraph AWS[AWS Cloud]
        subgraph CP[AWS CodePipeline]
            CC[CodeCommit<br/>Source] --> CB[CodeBuild<br/>Build] --> CD[CodeDeploy<br/>Deploy]
        end

        S3[(Amazon S3<br/>Artifact store)]
        CC -->|source artifact| S3
        S3 <-->|input / output| CB
        S3 -->|build artifact| CD

        subgraph EC2[Amazon EC2 - Ubuntu]
            NG[Nginx<br/>/var/www/html]
        end
        CD -->|deploy files| NG

        IAM[AWS IAM<br/>Roles and permissions]
    end

    User[Website user] -->|HTTP :80| NG
```

## AWS Services Used

| Service | Role in this project |
|---|---|
| AWS CodeCommit | Stores the website source code and provides the pipeline source revision. |
| AWS CodePipeline | Orchestrates the source, build and deployment stages. |
| AWS CodeBuild | Runs the commands defined in `buildspec.yml` and produces the output artifact. |
| Amazon S3 | Stores the artifact passed between pipeline stages. |
| AWS CodeDeploy | Deploys the artifact to the EC2 instance using `appspec.yml` and lifecycle scripts. |
| Amazon EC2 | Hosts the deployed website. |
| AWS IAM | Supplies permissions to the pipeline services and EC2 deployment agent. |

## Repository Structure

```text
AWS_cicd/
├── appspec.yml
├── buildspec.yml
├── index.html
├── styles.css
├── scripts/
│   ├── install_nginx.sh
│   └── start_nginx.sh
└── README.md
```

## How the Pipeline Works

1. **Source – CodeCommit:** The website files are committed to the CodeCommit repository.
2. **Orchestration – CodePipeline:** A pipeline execution starts from the configured source revision and runs the configured stages.
3. **Build – CodeBuild:** CodeBuild reads `buildspec.yml`, runs its commands and collects the files listed under `artifacts`.
4. **Artifact storage – S3:** CodePipeline stores the output artifact in the configured S3 artifact store.
5. **Deployment – CodeDeploy:** CodeDeploy retrieves the deployment revision and uses `appspec.yml` to copy the website files to the EC2 instance.
6. **Web server – Nginx:** CodeDeploy lifecycle hooks run the shell scripts to install, start and enable Nginx.
7. **Access:** Once deployment succeeds and the EC2 security group allows HTTP traffic, open the instance's public IP address in a browser.

## Configuration Files

### `buildspec.yml`

The current build specification uses version `0.2` and defines these phases:

- `install`: updates package information and installs Nginx in the CodeBuild build environment.
- `build`: runs the configured build commands.
- `post_build`: prints a completion message.
- `artifacts`: includes files matching `**/*` in the build output.

### `appspec.yml`

The CodeDeploy AppSpec file:

- Declares a Linux deployment.
- Copies the revision contents (`/`) to `/var/www/html/`.
- Runs `scripts/install_nginx.sh` during the `AfterInstall` lifecycle event.
- Runs `scripts/start_nginx.sh` during the `ApplicationStart` lifecycle event.

### `scripts/install_nginx.sh`

```bash
#!/bin/bash
sudo apt-get update
sudo apt-get install -y nginx
```

This script updates package information and installs Nginx on the EC2 deployment instance.

### `scripts/start_nginx.sh`

```bash
#!/bin/bash
sudo systemctl start nginx
sudo systemctl enable nginx
```

This script starts Nginx and enables it to start automatically when the instance boots.

## Prerequisites

- An AWS account with access to CodeCommit, CodeBuild, CodePipeline, CodeDeploy, S3, EC2 and IAM.
- A CodeCommit repository containing this project.
- An EC2 Linux instance configured as a CodeDeploy deployment target.
- The CodeDeploy agent installed and running on the EC2 instance.
- Appropriate IAM service roles, instance profile and permissions.
- A CodePipeline configured with CodeCommit as its source, CodeBuild as its build action and CodeDeploy as its deploy action.
- An S3 bucket configured as the CodePipeline artifact store.

## Deployment and Verification

1. Commit and push the project files to the configured CodeCommit repository.
2. Open CodePipeline in the AWS Console and check the pipeline execution.
3. Confirm that the source, build and deploy stages complete successfully.
4. Open the CodeDeploy deployment details and verify that the EC2 instance deployment succeeds.
5. Confirm that Nginx is active on the EC2 instance.
6. Check that the EC2 security group permits inbound HTTP traffic on port `80`.

## Key Concepts Practiced

- AWS-native CI/CD pipeline design and integration.
- Source control with AWS CodeCommit.
- Build automation with AWS CodeBuild.
- Pipeline orchestration with AWS CodePipeline.
- Artifact handling with Amazon S3.
- EC2 application deployment with AWS CodeDeploy.
- Deployment lifecycle hooks and AppSpec configuration.
- Linux administration, Bash scripting and Nginx.
- IAM permissions and deployment troubleshooting.

## Notes
- The `buildspec.yml` installs Nginx in the CodeBuild environment, while `install_nginx.sh` installs Nginx on the EC2 deployment target. These are separate environments.
- The CodeBuild command that copies files to `/var/www/html/` runs inside the CodeBuild build environment. The actual EC2 deployment destination is defined separately in `appspec.yml`.
- Ensure the CodeDeploy agent, IAM permissions, instance profile, target configuration and security group are configured in AWS; they are not represented by files in this repository.

## Author

**Ritesh Pawar**

Cloud & DevOps Enthusiast

[LinkedIn](https://www.linkedin.com/in/ritesh-pawar-a9579b336)
