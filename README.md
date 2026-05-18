# Crossplane + LocalStack: Local Infrastructure Platform

This project demonstrates a production-ready **Infrastructure-as-Code (IaC)** pattern using **Crossplane** to manage AWS resources locally via **LocalStack**. 

By using Crossplane as a Kubernetes-native control plane, we can manage cloud infrastructure with the same YAML patterns used for applications, enabling a unified GitOps workflow.

## 🏗️ Architecture

The following diagram shows how Crossplane manages the lifecycle of AWS resources within a local Kubernetes cluster, targeting a LocalStack endpoint.

```mermaid
graph TD
    subgraph "Kubernetes (Kind/Minikube)"
        CP[Crossplane Controller]
        PC[ProviderConfig: ministack]
        
        subgraph "Managed Resources"
            S3[Bucket: mac-crossplane-v1]
            IAM[IAM User & Policy]
            EC2[Instance: dev-server]
        end
    end

    subgraph "LocalStack (Docker)"
        LS_S3[(S3 Service)]
        LS_IAM[IAM Service]
        LS_EC2[EC2 Service]
    end

    CP --> PC
    PC --> LS_S3
    PC --> LS_IAM
    PC --> LS_EC2

    S3 -.->|Managed by| CP
    IAM -.->|Managed by| CP
    EC2 -.->|Managed by| CP
```

## 🚀 Key Features
- **Local Infrastructure Testing:** Deploy S3, IAM, and EC2 resources locally without AWS costs.
- **Crossplane Managed Resources (MRs):** Deep-dive into Upbound AWS providers (S3, IAM, EC2).
- **Self-Healing Infrastructure:** Crossplane reconciliation loop ensures the local state always matches the YAML definition.
- **GitOps Ready:** Standardized directory structure for `ProviderConfigs` and `Managed Resources`.

## 🛠️ Stack
- **Crossplane:** v1.15+
- **Upbound AWS Providers:** S3, IAM, EC2
- **LocalStack:** Community Edition (simulating AWS services)
- **Kubernetes:** local cluster (ministack)

## 📂 Project Structure
- `providerconfig.yml`: Configures the connection to LocalStack.
- `s3.yml`: Managed S3 Bucket definition.
- `iam.yml`: Managed IAM User, Policy, and Attachment.
- `ec2.yml`: Managed EC2 Instance (t3.micro).

## 🔧 Getting Started
1. **Install Crossplane** on your cluster.
2. **Apply the AWS Provider** for S3, IAM, and EC2.
3. **Configure the Secret** for LocalStack credentials:
   ```bash
   kubectl create secret generic aws-creds -n crossplane-system --from-file=creds=~/.aws/credentials
   ```
4. **Apply the configuration**:
   ```bash
   kubectl apply -f providerconfig.yml
   kubectl apply -f s3.yml
   kubectl apply -f iam.yml
   kubectl apply -f ec2.yml
   ```

---
*Created as part of a Crossplane deep-dive exercise.*
