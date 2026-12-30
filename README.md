# ChatOps – Continuous Deployment on AWS EKS using Jenkins and Argo CD

## About This Repository

This repository manages the Kubernetes deployment configuration for ChatOps, a Django-based chat application.

The application source code is maintained in a separate repository.

[ChatOps Application and CI Repository](https://github.com/OM0126/chatapp_with_jenkins)

When I started this project, my application was running locally on my laptop.

After containerizing it and building a Jenkins CI pipeline, I had a working Docker image. However, I still had to manually update the Kubernetes deployment whenever a new version was available.

I wanted to understand how teams automate this process.

My goal was simple.

Whenever I push an application change to GitHub, Jenkins should build a new Docker image, update the deployment configuration and allow Kubernetes to deploy the new version automatically.

To achieve this, I created a separate CD pipeline and integrated it with Argo CD.

This repository contains the Kubernetes application configuration that Argo CD monitors.

## Project Overview

| Component | Configuration |
|---|---|
| Application | ChatOps |
| Backend | Django |
| Application Server | Gunicorn |
| Database | PostgreSQL 16 |
| Container Registry | Docker Hub |
| Container Orchestration | Kubernetes |
| Kubernetes Platform | AWS EKS |
| AWS Region | ap-south-1, Mumbai |
| EKS Cluster | chatapp-cluster |
| Worker Nodes | 3 |
| Application Replicas | 2 |
| Deployment Strategy | RollingUpdate |
| Deployment Automation | Jenkins |
| GitOps Controller | Argo CD |
| External Access | AWS LoadBalancer |
| Persistent Storage | AWS EBS gp3 |
| Database Storage | 5 GiB |
| DNS Provider | DNSExit |
| Application Domain | www.chatops.publicvm.com |

## Repository Structure

```text
chatapp_with_jenkins-CD-/
│
├── Jenkinsfile
├── deployment.yaml
├── service.yaml
└── README.md
```

| File | Responsibility |
|---|---|
| Jenkinsfile | Updates the application image tag and pushes the deployment changes |
| deployment.yaml | Defines application replicas, Docker image, resources and container configuration |
| service.yaml | Exposes the application through an AWS LoadBalancer |
| README.md | Documents the deployment architecture and configuration |

The PostgreSQL workload, Kubernetes Secrets, EBS StorageClass and database PVC were provisioned separately during this project.

These resources must exist before deploying the PostgreSQL-dependent application.

## Why I Used a Separate CD Repository

I wanted to separate the application development process from the deployment process.

The application repository contains Python code, Django configuration, HTML templates, dependencies, the Dockerfile and the CI pipeline.

This repository contains the Kubernetes application manifests and the CD pipeline.

| CI Repository | CD Repository |
|---|---|
| Application source code | Kubernetes configuration |
| Application testing | Deployment configuration updates |
| Docker image creation | Docker image version selection |
| SonarQube analysis | Kubernetes manifests |
| Trivy scanning | GitOps integration |
| Docker Hub publication | Argo CD synchronization |

This approach allows me to track which application version should be running in Kubernetes by checking the Git history of the deployment repository.

## Complete Infrastructure Architecture

```mermaid
flowchart TD

    DEV["Developer"]
    CI_REPO["GitHub CI Repository"]
    CD_REPO["GitHub CD Repository"]
    REG["Docker Hub"]

    DEV -->|"Push Application Code"| CI_REPO

    subgraph JENKINS["Jenkins Infrastructure"]
        CONTROLLER["Jenkins Controller"]
        AGENT["Jenkins Agent"]
        CI["CI Pipeline"]
        CD["CD Pipeline"]

        CONTROLLER --> AGENT
        AGENT --> CI
        CI -->|"IMAGE_TAG"| CD
    end

    CI_REPO --> CONTROLLER
    CI -->|"Publish Docker Image"| REG
    CD -->|"Update Deployment Manifest"| CD_REPO

    subgraph AWS["AWS Mumbai Region"]

        subgraph CLUSTER["Amazon EKS Cluster"]

            ARGO["Argo CD"]
            DEPLOY["ChatOps Deployment"]
            RS["ReplicaSet"]
            POD1["Django Pod 1"]
            POD2["Django Pod 2"]
            SERVICE["Kubernetes Service"]
            DBSERVICE["PostgreSQL Service"]
            POSTGRES["PostgreSQL Pod"]
            SECRET["Kubernetes Secret"]
            PVC["Persistent Volume Claim"]

            ARGO --> DEPLOY
            DEPLOY --> RS
            RS --> POD1
            RS --> POD2

            SERVICE --> POD1
            SERVICE --> POD2

            SECRET -.-> POD1
            SECRET -.-> POD2

            POD1 --> DBSERVICE
            POD2 --> DBSERVICE
            DBSERVICE --> POSTGRES
            POSTGRES --> PVC

        end

        LB["AWS Elastic Load Balancer"]
        EBS["AWS EBS gp3 Volume"]

        LB --> SERVICE
        PVC --> EBS
    end

    CD_REPO -->|"GitOps Sync"| ARGO
    REG -.->|"Pull Image"| POD1
    REG -.->|"Pull Image"| POD2

    USER["Internet Users"]
    DNS["Custom Domain"]

    USER --> DNS
    DNS --> LB
```

## AWS Infrastructure

I used AWS EKS to run the application inside a managed Kubernetes environment.

The infrastructure includes an EKS cluster with three worker nodes in the Mumbai region.

A separate EC2 bootstrap server was used to manage AWS and Kubernetes resources.

### Infrastructure Components

| Component | Responsibility |
|---|---|
| Jenkins Controller | Manages and schedules pipeline executions |
| Jenkins Agent | Executes build and deployment pipeline tasks |
| EKS Bootstrap Server | Provides access to AWS CLI, eksctl, kubectl and Argo CD CLI |
| EKS Control Plane | Manages the Kubernetes cluster |
| EC2 Worker Nodes | Run application and database workloads |
| AWS LoadBalancer | Provides external application access |
| AWS EBS | Stores PostgreSQL data |
| AWS IAM | Manages permissions for AWS resources |

The bootstrap server and Kubernetes cluster were located in different AWS regions.

This helped me understand how Kubernetes clients communicate with a remote cluster through its API endpoint.

## Kubernetes Architecture

The application is deployed using a Kubernetes Deployment with two replicas.

Kubernetes manages the application pods and attempts to maintain the desired number of running replicas.

```mermaid
flowchart TD
    API["Kubernetes API"]
    DEP["Deployment"]
    RS["ReplicaSet"]

    API --> DEP
    DEP --> RS

    subgraph WORKERS["EKS Worker Nodes"]
        subgraph NODE1["Worker Node 1"]
            POD1["ChatOps Pod"]
        end

        subgraph NODE2["Worker Node 2"]
            POD2["ChatOps Pod"]
        end

        subgraph NODE3["Worker Node 3"]
            POSTGRES["PostgreSQL Pod"]
        end
    end

    RS --> POD1
    RS --> POD2

    POD1 --> POSTGRES
    POD2 --> POSTGRES

    POSTGRES --> EBS["AWS EBS Volume"]
```

This diagram represents one possible placement of the workloads. Kubernetes decides the actual pod placement based on available resources and scheduling constraints.

## Continuous Deployment Pipeline

The Jenkins CD pipeline is responsible for updating the Kubernetes deployment configuration.

It receives the Docker image tag generated by the CI pipeline.

### Jenkins CD Pipeline

<img width="1543" height="794" alt="Screenshot from 2026-12-27 23-45-50" src="https://github.com/user-attachments/assets/4a778312-496e-4f1c-be93-e539cc5bf26f" />


The screenshot shows a successful CD pipeline execution where Jenkins updated the deployment image tag and pushed the changes to the GitHub repository.

### Pipeline Stages

| Stage | Responsibility |
|---|---|
| Cleanup Workspace | Removes previous workspace files |
| Checkout from SCM | Downloads the latest CD repository |
| Update the Deployment Tags | Updates the Docker image version in deployment.yaml |
| Push the Changed Deployment File to Git | Commits and pushes the updated manifest |

The Jenkins CD pipeline updates Git.

Argo CD handles synchronization with the Kubernetes cluster.

## How Continuous Deployment Works

### Step 1. Receive the Docker Image Tag

The CI pipeline creates and publishes a versioned Docker image.

For example:

```text
om0126/chat-app-pipeline:1.0.0-19
```

The corresponding tag is passed to the CD pipeline as a Jenkins string parameter.

```text
IMAGE_TAG=1.0.0-19
```

### Step 2. Checkout the CD Repository

Jenkins downloads the latest Kubernetes configuration from GitHub.

```bash
git clone https://github.com/OM0126/chatapp_with_jenkins-CD-.git
```

### Step 3. Update the Deployment Manifest

Jenkins updates the image field inside deployment.yaml.

For example, an existing image configuration might look like this.

```yaml
image: om0126/chat-app-pipeline:1.0.0-18
```

After receiving the new image tag, Jenkins changes it to the following.

```yaml
image: om0126/chat-app-pipeline:1.0.0-19
```

The pipeline uses a shell command to perform the update automatically.

```bash
sed -i \
  "s|image:.*|image: om0126/chat-app-pipeline:${IMAGE_TAG}|g" \
  deployment.yaml
```

The current manifest contains a single application container.

### Step 4. Commit and Push the Changes

The updated configuration is committed to GitHub.

```bash
git add deployment.yaml

git commit -m "Updated Deployment Manifest"

git push origin HEAD:main
```

Jenkins uses stored GitHub credentials to perform the push.

### Step 5. Argo CD Detects the Changes

Argo CD monitors the CD repository.

When it detects a difference between the desired configuration stored in Git and the configuration running inside Kubernetes, it synchronizes the changes according to the configured sync policy.

### Step 6. Kubernetes Performs a Rolling Update

Kubernetes creates a new ReplicaSet for the updated Deployment.

New application pods are created using the new Docker image.

The previous pods are gradually removed according to the rolling update configuration.

```mermaid
flowchart TD
    A["GitHub Manifest Updated"]
    B["Argo CD Detects Change"]
    C["Deployment Updated"]
    D["New ReplicaSet Created"]
    E["New Application Pods Started"]
    F["Old ReplicaSet Scaled Down"]
    G["Rollout Status Verified"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
```

A successful Git update or Argo CD synchronization does not guarantee that the application is healthy.

The application rollout and database connectivity must also be verified.

## Kubernetes Deployment Configuration

The application Deployment manages two replicas of the Django application.

An example of the deployment configuration is shown below.

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: chat-app

spec:
  replicas: 2

  selector:
    matchLabels:
      app: chat-app

  template:
    metadata:
      labels:
        app: chat-app

    spec:
      containers:
        - name: chat-app
          image: om0126/chat-app-pipeline:1.0.0-19

          envFrom:
            - secretRef:
                name: django-db-secret

          resources:
            requests:
              cpu: "100m"
              memory: "128Mi"

            limits:
              cpu: "500m"
              memory: "256Mi"

          ports:
            - containerPort: 8000
```

The image tag shown above is an example from the deployment history. Jenkins manages the current tag in deployment.yaml.

### Resource Configuration

| Resource | Request | Limit |
|---|---|---|
| CPU | 100m | 500m |
| Memory | 128Mi | 256Mi |

Resource requests help Kubernetes determine where a pod can be scheduled.

Resource limits control how much CPU and memory the container can consume.

I introduced these settings after facing a scheduling problem during a rolling deployment.

## Kubernetes Service and Networking

The application is exposed using a Kubernetes Service of type LoadBalancer.

```yaml
apiVersion: v1
kind: Service

metadata:
  name: chat-app-service

spec:
  type: LoadBalancer

  selector:
    app: chat-app

  ports:
    - protocol: TCP
      port: 80
      targetPort: 8000
```

### Understanding the Ports

| Port | Purpose |
|---|---|
| 80 | Public HTTP application access |
| 8000 | Gunicorn application port |
| 5432 | PostgreSQL database communication |
| 8080 | Original public application port before the domain configuration |

The Kubernetes Service receives traffic on port 80 and forwards it to the application container on port 8000.

The application can be accessed without entering a custom port number in the browser.

## Custom Domain Configuration

Initially, the application was accessible using the AWS LoadBalancer DNS name.

The AWS-generated hostname was long and difficult to remember.

I configured a custom domain using DNSExit and created a CNAME record pointing to the AWS LoadBalancer hostname.

| Record Type | Configuration |
|---|---|
| CNAME | www |
| Domain | chatops.publicvm.com |
| Target | AWS LoadBalancer DNS hostname |
| Public Port | 80 |

Configured application URL:

http://www.chatops.publicvm.com

### Request Flow

```mermaid
flowchart TD
    A["User Browser"]
    B["www.chatops.publicvm.com"]
    C["DNS CNAME Resolution"]
    D["AWS LoadBalancer"]
    E["Kubernetes Service"]
    F["Django Application Pods"]
    G["PostgreSQL Database"]

    A --> B
    B --> C
    C --> D
    D -->|"Port 80"| E
    E -->|"Port 8000"| F
    F -->|"Port 5432"| G
```

DNS resolution and HTTP responses were verified from the AWS bootstrap server.

HTTPS configuration and consistent access across external networks are still pending.

## PostgreSQL Deployment

The application initially used SQLite during local development.

When I deployed multiple application replicas, each application pod maintained an independent SQLite database.

This caused inconsistent application data.

To solve this problem, I deployed PostgreSQL inside the EKS cluster.

Both application pods now use a shared PostgreSQL database through a Kubernetes Service.

### PostgreSQL Configuration

| Property | Value |
|---|---|
| Database Engine | PostgreSQL |
| Version | 16 |
| Kubernetes Pod | postgres-0 |
| Service Name | postgres |
| Database Name | chatapp |
| Database Port | 5432 |
| Storage | 5 GiB |
| Persistent Volume Claim | postgres-pvc |
| StorageClass | chatapp-gp3 |

The PostgreSQL deployment uses a single database replica.

The database is accessible through the Kubernetes cluster network and does not require a public LoadBalancer.

## Persistent Storage Using AWS EBS

Containers and pods can be replaced during application failures, updates or maintenance.

I wanted the database data to survive PostgreSQL pod replacement.

For this reason, I configured persistent storage using AWS EBS.

### Storage Architecture

```mermaid
flowchart TD
    APP1["Django Pod 1"]
    APP2["Django Pod 2"]
    SERVICE["PostgreSQL Service"]
    PG["PostgreSQL Pod"]
    PVC["Persistent Volume Claim"]
    PV["Persistent Volume"]
    EBS["AWS EBS gp3 Volume"]
    CSI["AWS EBS CSI Driver"]
    SC["StorageClass"]

    APP1 --> SERVICE
    APP2 --> SERVICE
    SERVICE --> PG
    PG --> PVC
    PVC --> PV
    PV --> EBS

    SC -.-> PVC
    CSI -.->|"Provision and Attach"| EBS
```

### Storage Components

| Component | Responsibility |
|---|---|
| EBS CSI Driver | Manages EBS volume provisioning and attachment |
| StorageClass | Defines the storage configuration |
| Persistent Volume Claim | Requests storage for PostgreSQL |
| Persistent Volume | Represents the allocated storage |
| AWS EBS | Provides persistent block storage |

### Storage Configuration

| Property | Value |
|---|---|
| StorageClass | chatapp-gp3 |
| Provisioner | ebs.csi.aws.com |
| Volume Type | gp3 |
| Capacity | 5Gi |
| Access Mode | ReadWriteOnce |
| Reclaim Policy | Retain |
| Volume Binding Mode | WaitForFirstConsumer |
| Volume Expansion | Enabled |

The Retain policy helps preserve the underlying storage when a Persistent Volume Claim is deleted.

Retained volumes require manual management and can continue generating AWS charges.

Persistent storage protects against ordinary pod replacement. Database backups and high availability require additional configuration.

## Kubernetes Secrets

The application database configuration is provided using a Kubernetes Secret.

```yaml
envFrom:
  - secretRef:
      name: django-db-secret
```

The Secret contains the following environment variables.

```text
DB_NAME
DB_USER
DB_PASSWORD
DB_HOST
DB_PORT
```

Django reads these values from the container environment.

This allows the application image to remain independent of the deployed database credentials.

Actual secret values are not included in this repository.

## Argo CD Integration

Argo CD was installed inside the Kubernetes cluster and configured to monitor this repository.

### Argo CD Application Configuration

| Property | Value |
|---|---|
| Application Name | chat-app |
| Repository | chatapp_with_jenkins-CD- |
| Target Revision | HEAD |
| Repository Path | ./ |
| Destination Namespace | default |
| Sync Policy | Automated |
| Pruning | Enabled |

### How GitOps Works in This Project

Git contains the desired state of the application.

Kubernetes contains the actual running state.

Argo CD compares these two states and applies changes according to the synchronization policy.

```mermaid
flowchart TD
    GIT["Desired State in Git"]
    ARGO["Argo CD"]
    K8S["Actual Kubernetes State"]
    CHECK{"States Match?"}
    SYNC["Synchronize Changes"]
    STATUS["Synced"]
    HEALTH["Check Application Health"]

    GIT --> ARGO
    K8S --> ARGO
    ARGO --> CHECK

    CHECK -->|"No"| SYNC
    SYNC --> K8S

    CHECK -->|"Yes"| STATUS
    STATUS --> HEALTH
```

This approach allows deployment changes to be tracked through Git commits.

It also makes it easier to identify which application version was deployed and when the deployment configuration changed.

## Deployment Verification

The following commands were useful while managing and troubleshooting this project.

### Connect to the EKS Cluster

```bash
aws eks update-kubeconfig \
  --region ap-south-1 \
  --name chatapp-cluster
```

### Check Worker Nodes

```bash
kubectl get nodes -o wide
```

### Check Running Pods

```bash
kubectl get pods -o wide
```

### Check Application Deployment

```bash
kubectl get deployment chat-app
```

### Check Application Service

```bash
kubectl get svc chat-app-service
```

### Check Deployed Docker Image

```bash
kubectl get deployment chat-app \
  -o jsonpath='{.spec.template.spec.containers[0].image}'
```

### Check Deployment Rollout

```bash
kubectl rollout status deployment/chat-app
```

### Check Application Logs

```bash
kubectl logs deployment/chat-app --tail=100
```

### Check Database Connectivity

```bash
kubectl exec deployment/chat-app -- \
  python manage.py shell -c \
  "from django.db import connection; connection.ensure_connection(); print(connection.vendor)"
```

Expected output:

```text
postgresql
```

### Check Persistent Storage

```bash
kubectl get storageclass

kubectl get pvc

kubectl get pv
```

### Check Resource Usage

```bash
kubectl top nodes

kubectl top pods
```

### Check Argo CD Application

```bash
argocd app get chat-app
```

### Check DNS Resolution

```bash
nslookup www.chatops.publicvm.com
```

### Check Application Response

```bash
curl -I --max-time 10 http://www.chatops.publicvm.com
```

Expected response from a working HTTP connection:

```text
HTTP/1.1 200 OK
Server: gunicorn
```

## Problems I Faced During Deployment

Most of my learning happened while troubleshooting deployment failures.

### 1. Incorrect Application Port

The application pods were running, but the website was inaccessible.

After checking the application logs, I found that Gunicorn was listening on port 8000.

The Kubernetes Service was forwarding requests to port 8080.

```text
Gunicorn Listening Port: 8000
Service Target Port: 8080
```

I corrected the targetPort in the Service configuration.

This taught me that a running pod does not guarantee that application traffic is reaching the correct port.

### 2. Insufficient CPU During Deployment

During a rolling update, a new application pod remained in the Pending state.

The Kubernetes scheduler reported:

```text
0/3 nodes are available:
3 Insufficient cpu.
```

I checked the allocatable CPU and allocated resource requests on each worker node.

```bash
kubectl describe nodes

kubectl top nodes
```

Although actual CPU usage was low, Kubernetes could not schedule the new pod because of its requested resources.

I adjusted the application CPU and memory requests to better fit the available cluster capacity.

This helped me understand the difference between actual resource usage and Kubernetes resource reservations.

### 3. PostgreSQL PVC Remained Pending

When configuring persistent storage, I noticed that the required AWS EBS CSI driver was missing.

I installed and verified the AWS EBS CSI add-on and created a gp3 StorageClass.

```bash
kubectl get csidrivers

kubectl get pods -n kube-system
```

The Persistent Volume Claim initially remained Pending because the StorageClass used WaitForFirstConsumer.

Once the PostgreSQL workload was scheduled, the EBS volume was provisioned and the claim became Bound.

### 4. Jenkins CD Pipeline Checkout Failure

The CD pipeline failed with the following error.

```text
Could not resolve hostname https
```

After checking the Jenkinsfile, I found an incorrectly formatted GitHub repository URL.

The repository URL was missing the two forward slashes after HTTPS.

Correcting the repository URL resolved the checkout failure.

### 5. Argo CD Was Synced but the Application Was Failing

This was one of the most important lessons from the project.

Argo CD successfully synchronized the latest deployment configuration, but the application pods were repeatedly restarting.

The Deployment showed zero available replicas.

I checked the following resources.

```bash
kubectl get pods

kubectl get rs

kubectl describe deployment chat-app

kubectl describe pod <pod-name>

kubectl logs <pod-name> --previous
```

The application had startup problems during the transition to PostgreSQL.

I worked through the database configuration, dependency installation and migration compatibility issues before deploying the corrected application.

I learned that Argo CD synchronization and application health represent different things.

| Status | Meaning |
|---|---|
| Synced | The Kubernetes configuration matches Git |
| Healthy | The monitored resources meet their health checks |
| Progressing | Resources are being updated or becoming ready |
| Degraded | A monitored resource has a health problem |
| OutOfSync | The running configuration differs from Git |

### 6. Custom Domain and LoadBalancer Configuration

Initially, applications were accessed through the AWS LoadBalancer hostname using port 8080.

I configured a custom domain using a DNS CNAME record.

I also updated the Kubernetes Service to expose port 80 while keeping the internal application port at 8000.

This allowed the application to respond through the custom domain without requiring an explicit port number.

I used nslookup and curl to verify DNS resolution and HTTP connectivity.

During testing, the application responded successfully from AWS while some external network requests timed out. Investigating those network-specific issues remains part of the project.

## Rollback Strategy

Versioned Docker images make it possible to return to a previous application version.

If a deployment introduces an application failure, the previous working image tag can be restored in deployment.yaml.



After committing the change, Argo CD can synchronize the previous image version.

Before rolling back an application version, database migration compatibility must also be checked.

Using Git for rollback keeps the desired deployment state consistent with the repository history.

## What I Learned from This Project

This project helped me understand how different infrastructure components work together.

Some of the main concepts I learned include:

- AWS EKS cluster management
- Kubernetes Deployments and ReplicaSets
- Kubernetes Services and networking
- Container resource requests and limits
- Kubernetes scheduling
- Rolling deployments
- Docker image versioning
- Jenkins pipeline integration
- GitOps deployment using Argo CD
- AWS EBS CSI integration
- Persistent Volumes and Persistent Volume Claims
- PostgreSQL deployment
- Kubernetes Secrets
- DNS and LoadBalancer configuration
- Application troubleshooting
- Infrastructure troubleshooting

I also learned that deploying an application is only one part of the process.

Understanding why an application is failing, identifying the correct component and safely fixing the problem are equally important.

## Current Limitations

This project was built as a practical learning environment.

The application uses multiple replicas, but some infrastructure components still require improvements before a production deployment.

Current limitations include:

- Single PostgreSQL replica
- No automated database backup configuration
- HTTP-based application access
- No dedicated application readiness and liveness probes in the documented deployment
- No centralized monitoring and logging
- Some infrastructure resources are provisioned separately from GitOps
- No automatic scaling configuration
- Security scans currently report findings without enforcing release restrictions

## Future Improvements

- Configure HTTPS using AWS Certificate Manager and a compatible load balancer.
- Configure Kubernetes readiness and liveness probes.
- Implement Horizontal Pod Autoscaling.
- Integrate Prometheus and Grafana.
- Configure centralized logging.
- Automate PostgreSQL backups.
- Introduce infrastructure provisioning using Terraform.
- Improve secret management.
- Implement separate development and production environments.
- Add deployment health verification to the pipeline.
- Move database infrastructure configuration into a controlled GitOps workflow.
- Improve application and infrastructure security.

## Related Links

### Application and CI Repository

https://github.com/OM0126/chatapp_with_jenkins

### Continuous Deployment Repository

https://github.com/OM0126/chatapp_with_jenkins-CD-

### Docker Hub

https://hub.docker.com/r/om0126/chat-app-pipeline

## Author

Om Yengantiwar

B.Tech Computer Science and Engineering

Marwadi University

GitHub: [OM0126](https://github.com/OM0126)

---

I started this project to learn how to deploy a Django application.

By the end of it, I had spent time understanding Linux, networking, Docker, Kubernetes, databases, cloud infrastructure, automation and troubleshooting.

The configuration files in this repository are the result of that learning process.
