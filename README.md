# AWS DevSecOps CI/CD Pipeline

## Live Application
[View App](http://13.222.3.149)

## Application Code Repository
[devsecops-pipeline](https://github.com/shakir939/devsecops-pipeline)

## Architecture

Developer pushes code to GitHub
↓
CodePipeline triggers automatically
↓
CodeBuild runs security scans
(SAST, dependency check, secrets scan)
↓
Security gate — pass or fail
↓
CodeDeploy pushes to EC2
↓
Application live

## What I Built
A fully automated DevSecOps pipeline that pulls code from GitHub, runs three layers of security scanning, and deploys to EC2 automatically on every push. Security is enforced as a gate — code cannot reach production without passing all scans.

## Pipeline Stages

| Stage | Tool | Purpose |
|---|---|---|
| Source | GitHub + CodePipeline | Triggers on every push to main |
| Build + Scan | CodeBuild + Bandit + Safety | Runs security scans as a gate |
| Deploy | CodeDeploy | Pushes to EC2 on scan pass |

## Security Scans Implemented
- **SAST (Static Application Security Testing)** — Bandit scans Python code for security vulnerabilities
- **Dependency Scanning** — Safety checks requirements.txt against known CVE database
- **Secrets Detection** — grep scan for hardcoded passwords, API keys, and credentials

## Services Used
| Service | Purpose |
|---|---|
| CodePipeline | Pipeline orchestration |
| CodeBuild | Build and security scanning environment |
| CodeDeploy | Automated deployment to EC2 |
| EC2 | Deployment target running Flask app |
| IAM | Least privilege roles for each pipeline stage |
| GitHub | Source code repository and pipeline trigger |

## IAM Roles Created
- `codepipeline-devsecops-role` — CodePipeline service role
- `codedeploy-service-role` — CodeDeploy service role
- `devsecops-ec2-role` — EC2 instance profile for CodeDeploy agent

## What I Learned
- How to wire GitHub to AWS CodePipeline via GitHub App connection
- How to write a buildspec.yml that runs real security tools
- Debugging CodeDeploy lifecycle hook failures (foreground vs background process)
- How IAM roles chain across pipeline stages
- Why security scanning belongs in the pipeline, not after deployment

## Screenshots
### CodePipeline — All Stages Green
![CodePipeline](codepipeline.png)

### CodeBuild — Security Scans
![CodeBuild](codebuild.png)

### CodeDeploy — Successful Deployment
![CodeDeploy](codedeploy.png)

### EC2 Instance
![EC2](ec2.png)

### Live Application
![Live App](live-app.png)
