# End-to-End CI/CD Pipeline for Java Application using Azure DevOps and AKS
  
This is an **Azure DevOps CI/CD pipeline** that build, test, analyze, scan, and deploy **Pet Clinic Java application** to an **Azure Kubernetes Service (AKS)** cluster.  
The pipeline runs on a **self-hosted Azure DevOps agent** and integrates with multiple tools such as **Maven**, **SonarQube**, **Docker**, **Trivy**, **Azure Container Registry (ACR)**, and **Kubernetes**.

![CI/CD Pipeline](./images/Azure%20Pipeline.svg)


## 🚀 Pipeline Stages Overview

The pipeline follows a multi-stage approach with the following stages:

```
Build and Analyze → Docker Build → Security Scan → Docker Push → Update k8s Manifests → Deploy
```

![Pipeline Stages](./images/Pipeline%20Stages.png)

### 1️⃣ **Build and Analyze Stage**
- **Purpose**: Build Java application using Maven and perform static code analysis using SonarQube
- **Key Steps**:
  - Prepare SonarQube analysis configuration
  - Execute Maven build with `clean verify sonar:sonar` goal
  - Publish JUnit test results
  - Publish SonarQube analysis results to SonarQube server

### 2️⃣ **Docker Build Stage**
- **Purpose**: Build Docker image from the compiled application
- **Key Steps**:
  - Build Docker image using the provided Dockerfile
  - Tag image with build ID for versioning

### 3️⃣ **Security Scan Stage**
- **Purpose**: Perform vulnerability scanning on the Docker image using Trivy
- **Key Steps**:
  - Scan Docker image for HIGH and CRITICAL vulnerabilities
  - Generate HTML report
  - Publish scan results as build artifacts

### 4️⃣ **Docker Push Stage**
- **Purpose**: Push the Docker image to Azure Container Registry (ACR)
- **Key Steps**:
  - Authenticate with Azure Container Registry
  - Push the built Docker image with the build-specific tag

### 5️⃣ **Update Kubernetes Manifests Stage**
- **Purpose**: Update Kubernetes deployment files with new image version
- **Key Steps**:
  - Clone the Git repository containing Kubernetes manifests
  - Update the image name in `k8s/petclinic.yml` file with the new image tag
  - Commit and push changes back to the repository
  - Use `[skip ci]` in commit message to avoid triggering another pipeline run
  - Use GitHub personal access token for authentication

### 6️⃣ **Deploy Stage**
- **Purpose**: Deploy the application to Azure Kubernetes Service (AKS)
- **Key Steps**:
  - Deploy Kubernetes manifests to AKS cluster
  - Use the updated container image
  - Deploy to `petclinic` namespace
  
- **Create ACR Secret in AKS**:
   - This step is not needed if AKS is integrated with ACR, but required if using a different registry.
   ```bash
   kubectl create secret docker-registry acr-secret \
   --namespace petclinic \
   --docker-server=moazfarrag.azurecr.io \
   --docker-username=<acr-username> \
   --docker-password=<acr-password>
   ```



## 🛠️ Prerequisites and Configuration

### 1. Azure DevOps Setup

#### Self-Hosted Agent Configuration
- **Agent Pool**: `Default`
- **Agent Name**: `azure-pipeline-agent`
- **Agent Setup**: Follow the official [Microsoft Documentation](https://learn.microsoft.com/en-us/azure/devops/pipelines/agents/v2-linux?view=azure-devops) to set up a self-hosted agent on your server.
- **Agent Security Group**: Allow inbound traffic on ports 22 (SSH), 80 (HTTP) and 9000 (SonarQube).
- **Requirements**: The agent must have the following tools installed:
  - Java JDK (for Maven builds)
  - Maven
  - Docker
  - Trivy (security scanner)
  - Git
  - kubectl (for Kubernetes deployments)
  - Azure CLI (for ACR and AKS interactions)
  - Docker Compose (optional, for local development)

- **SonarQube Configuration**
  1. **Run SonarQube Container**
     ```bash
     docker run -d --name sonarqube \
       -p 9000:9000 \
       -v sonarqube-volume:/opt/sonarqube/data \
       -v sonarqube-volume:/opt/sonarqube/logs \
       -v sonarqube-volume:/opt/sonarqube/extensions \
       sonarqube:lts-community
     ```

  2. **Access SonarQube**
     - Navigate to `http://your-server-ip:9000`
     - Login with `admin/admin`
     - Change the default password when prompted

  3. **Generate Token**
     - My Account → Security → Generate Token
     - Copy the generated token
     - You'll need this token for Azure DevOps service connection
    
  4. **Create SonarQube Service Connection in Azure DevOps**
     - Go to Project Settings → Service connections → New service connection
     - Select `SonarQube` and enter the required details
     - Use the generated token for authentication


### 2. ACR Setup

1. **Create Azure Container Registry**
   ```bash
   az acr create --resource-group <your-resource-group> --name <your-acr-name> --sku Basic
   ```

2. **Login to ACR**
   ```bash
   az acr login --name <your-acr-name>
   ```

3. **Create ACR Service Connection in Azure DevOps**
   - Go to Project Settings → Service connections → New service connection
   - Select `Azure Container Registry` and authenticate with Azure

### 3. AKS Setup

1. **Create Azure Kubernetes Service (AKS) Cluster**
   ```bash
   az aks create --resource-group <your-resource-group> --name <your-aks-name> --node-count 1  --generate-ssh-keys --attach-acr <your-acr-name>
   ```

2. **Get AKS Credentials**
   ```bash
   az aks get-credentials --resource-group <your-resource-group> --name <your-aks-name>
   ```

3. **Create AKS Service Connection in Azure DevOps**
   - Go to Project Settings → Service connections → New service connection
   - Select `Kubernetes` and authenticate with Azure



### 4. Service Connections Required

| Service Connection Name | Type | Purpose |
|------------------------|------|---------|
| `GitHub Connection` | GitHub | Access GitHub repository |
| `ACR Connection` | Azure Container Registry | Push/Pull Docker images |
| `sonarqube-connection` | SonarQube | Code quality analysis |
| `AKS Connection` | Kubernetes | Deploy to AKS cluster |

### 5. Variable Groups and Variables

#### Pipeline Variables
| Variable | Value | Description |
|----------|-------|-------------|
| `containerRegistryConnection` | `ACR Connection` | ACR service connection name |
| `containerRegistry` | `moazfarrag.azurecr.io` | ACR registry URL |
| `repository` | `pet-clinic` | ACR repository inside the registry |
| `tag` | `$(Build.BuildId)` | Dynamic tag using build ID |
| `htmlTemplate` | `@/usr/local/share/trivy/templates/html.tpl` | Trivy HTML template path |
| `imageName` | `$(containerRegistry)/$(repository):$(tag)` | Full image name |

#### Secret Variables
| Variable | Description |
|----------|-------------|
| `GitHubEmail` | Email for Git commits |
| `GitHubName` | Username for Git commits |
| `GitHubToken` | GitHub personal access token for repository access to the Agent |



## 🔒 Security Features

- **Static Code Analysis**: SonarQube integration for code quality and security
- **Container Security Scanning**: Trivy scans for vulnerabilities (HIGH and CRITICAL severity)
- **Secure Image Storage**: Images stored in Azure Container Registry
- **Image Pull Secret**: Secure authentication for pulling images from ACR (Not needed in this setup because AKS has ACR integration)

## 📊 Reporting and Monitoring

- **Test Results**: JUnit test results published and visualized
![Test Results](./images/Tests.png)
- **Trivy Security Reports**: Trivy HTML reports published as pipeline artifact
![Trivy Report](./images/Trivy%20Report.png)
- **SonarQube Reports**: Code quality metrics available in SonarQube server dashboard
![SonarQube Dashboard](./images/SonarQube.png)
