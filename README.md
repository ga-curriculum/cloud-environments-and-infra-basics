# Cloud Environments and Infrastructure Basics

**Session Time:** 120 minutes

---

## Table of Contents
1. The Role of Cloud Infrastructure in AI Workloads
2. Configuring Cloud Resources for AI Services
3. Evaluating Deployment Environments
4. Lab: Build Your First IaC Template
5. Wrap-Up and Reflection
6. Resources

---

## Module Overview

Explore how cloud platforms support scalable AI applications and distributed workloads. Transitioning a model from a local environment to a production system requires robust infrastructure. Gain practical experience provisioning and managing resources using AWS free-tier services, and understand how to automate these processes using Infrastructure as Code (IaC).

---

## Session Breakdown

| Segment | Topic                                  | Duration (minutes) |
|---------|----------------------------------------|--------------------|
| 1       | Introduction & Module Overview         | 10                 |
| 2       | The Role of Cloud Infrastructure in AI | 15                 |
| 3       | Configuring Resources with IaC         | 20                 |
| 4       | Evaluating Deployment Environments     | 15                 |
| 5       | Lab: Build Your First IaC Template     | 60                 |
| 6       | Wrap-Up and Reflection                 | 5                  |

---

## 1. The Role of Cloud Infrastructure in AI Workloads

**Learning Objective:** Identify the role of cloud infrastructure in supporting AI workloads.

AI workloads, particularly deep learning and large-scale data processing, require massive compute power (GPUs/TPUs), high-throughput storage, and low-latency networking.  

> The cloud provides on-demand access to these specialized resources without the need for heavy upfront capital expenditure (CapEx).  
> It allows engineering teams to elastically scale these resources up or down based on the exact phase of the  ML lifecycle.

In a typical ML workflow, stages such as Exploratory Data Analysis (EDA), Model Selection & Training, and Deployment & Monitoring require vastly different infrastructure profiles. 

- **Exploratory Data Analysis (EDA)**:
  <br/>During this phase, data scientists are querying large datasets to understand statistics and visualizations. The primary bottleneck here is data I/O. The cloud provides high-throughput storage (like AWS S3) and memory-optimized compute to load data quickly without needing expensive GPUs.<br/><br/>
- **Model Selection & Training**:
  <br/>This is the most computationally expensive phase. Training a deep neural network might require clusters of A100 GPUs. Instead of purchasing this hardware (heavy CapEx) for a training job that might only take 12 hours, the team spins up the specialized resources on-demand, pays only for the hours used, and terminates them immediately after. <br/><br/> 
- **Deployment & Monitoring**: 
  <br/>Once the model is live, the priority shifts to ensuring fast response times for end-users and continuous model performance measurement. The cloud provides low-latency networking and auto-scaling groups, allowing the serving infrastructure to automatically scale up during peak traffic hours and scale down to zero when idle.



```mermaid
graph TD
    %% Define styles
    classDef workflow fill:#f0f5ff,stroke:#2f54eb,stroke-width:2px,color:#000;
    classDef infra fill:#f6ffed,stroke:#52c41a,stroke-width:2px,color:#000;
    classDef value fill:#fff7e6,stroke:#fa8c16,stroke-width:2px,color:#000;

    subgraph ML_Workflow [Iterative ML Workflow Phases]
        direction TB
        EDA[Exploratory Data Analysis<br/>EDA]:::workflow
        Train[Model Selection & Training]:::workflow
        Deploy[Deployment & Monitoring]:::workflow
        
        EDA --> Train --> Deploy
    end

    subgraph Cloud_Infrastructure [Varying Infra Profiles]
        direction TB
        Storage[High-Throughput Storage<br/>Standard CPU Compute]:::infra
        Compute[Massive Compute Power<br/>On-Demand GPUs / TPUs]:::infra
        Network[Low-Latency Networking<br/>Elastic Serverless/Containers]:::infra
    end

    %% Map phases to infrastructure needs
    EDA -.->|Requires| Storage
    Train -.->|Requires| Compute
    Deploy -.->|Requires| Network

    %% The Cloud Advantage
    CapEx[☁️ Cloud Elasticity<br/>Scale up/down dynamically<br/>Zero Heavy Upfront CapEx]:::value

    Storage --> CapEx
    Compute --> CapEx
    Network --> CapEx
```

**Practical Example:** 

Imagine training a deep learning recommendation engine. Instead of purchasing a $15,000 dedicated GPU server that sits idle 80% of the time, your team can spin up an AWS EC2 P4 (GPU) instance for the 10 hours required to train the model, save the resulting artifacts to an Amazon S3 bucket, and terminate the instance. You only pay for the exact compute time used.

---

## 2. Configuring Cloud Resources for AI Services

**Learning Objective:** Configure cloud resources using AWS to host and manage AI services.

Manually clicking through a cloud provider's web console to set up servers is error-prone and non-scalable. Modern AI Systems Engineering relies on **Infrastructure as Code (IaC)**. 

Tools like Terraform allow you to define your infrastructure using declarative configuration files.  This ensures that your development, staging, and production environments are perfectly consistent and reproducible.


### Environment Setup

**1. Install Software**

<table>
<tr>
<th>Software / Tool</th>
<th>Instructions / Link</th>
</tr>
<tr>
<th>Install Terraform</th>
<th>

[macOS install instructions](https://developer.hashicorp.com/terraform/install#darwin)
<br/><br/>
[Linux instructions here](https://developer.hashicorp.com/terraform/install#linux)
<br/><br/>
[Windows - Download zip, extract and add to PATH](https://developer.hashicorp.com/terraform/install#windows)
<br/><br/>

> [!NOTE]
> Verify:
>```bash
>terraform version
>```

</th>
</tr>
<tr>
<th>Install AWS CLI</th>
<th>
<br/>

> macOS
> ```bash
> brew install awscli
> ```
<br/>

> Ubuntu / Debian
> ```bash
> sudo apt install awscli
> ```
<br/>

> Windows
> [Download the MSI installer](https://aws.amazon.com/cli/)

> [!NOTE]
> ```bash
> aws --version
> ```

</th>
</tr>
</table>


**2. Create an AWS IAM User with Programmatic Access**

Terraform needs AWS credentials to provision resources. Do **not** use your root account.

1. Sign in to the [AWS Console](https://console.aws.amazon.com)
2. Navigate to **IAM → Users → Create User**
3. Name the user `terraform-lab-user`
4. Attach the policy: `AmazonEC2FullAccess` and `AmazonS3FullAccess`
5. Under **Security Credentials**, click **Create Access Key** → choose **CLI**
6. Save the **Access Key ID** and **Secret Access Key** — you will not see these again


**3. Configure the AWS CLI**

```bash
aws configure
```

Enter when prompted:
```
AWS Access Key ID:     <your access key>
AWS Secret Access Key: <your secret key>
Default region name:   us-east-1
Default output format: json
```

> [!NOTE]
> Verify your credentials work:
> ```bash
> aws sts get-caller-identity
> ```

---

### **Practical Example:**<br/>
You need to deploy a trained classification model as a REST API. Using Terraform, you can write a script that automatically provisions the necessary network security groups, creates an EC2 instance, and configures an API Gateway. If the server crashes, Terraform can reproduce the exact same environment in minutes.

**Technical Suggestion - Basic Terraform Snippet:**

Here is a simplified example of how you define an AWS EC2 instance using Terraform syntax (HCL) to host a lightweight ML inference server:

```hcl
provider "aws" {
  region = "us-east-1"
}

resource "aws_instance" "ml_inference_server" {
  ami           = "ami-0c55b159cbfafe1f0" # Amazon Linux 2 AMI
  instance_type = "t2.micro"              # Free-tier eligible

  tags = {
    Name        = "AI-Model-Endpoint"
    Environment = "Production"
  }
}

```

---

## 3. Evaluating Deployment Environments

**Learning Objective:** Evaluate different deployment environments for scalability and cost-effectiveness.

Not all machine learning models require a dedicated server running 24/7. Aligning the deployment environment with the business problem ensures you do not overpay for idle compute or under-provision for traffic spikes.

When evaluating a business problem to choose the appropriate modern solution, you must assess performance requirements against infrastructure costs.

* **Serverless (e.g., AWS Lambda):** 
  <br/>Best for intermittent, lightweight inference (e.g., classifying an image only when a user uploads one). Scales to zero, meaning you pay nothing when idle.<br/><br/>
* **Containers (e.g., Amazon ECS / EKS):**
  <br/>Best for consistent, high-throughput microservices. Provides excellent control over the runtime environment.<br/><br/>
* **Dedicated Instances (e.g., EC2):**
  <br/>Best for heavy, continuous workloads requiring attached GPUs or specialized hardware.<br/><br/>

```mermaid
graph TD;
    A[Is inference continuous or sporadic?] -->|Sporadic / Event-Driven| B[Serverless Functions AWS Lambda];
    A -->|Continuous / High Traffic| C[Does it require custom GPU hardware?];
    C -->|Yes| D[Dedicated Compute AWS EC2 / SageMaker];
    C -->|No| E[Container Orchestration AWS EKS / ECS];

```

### **Practical Example:**
A fraud detection model that must process 5,000 credit card transactions per second requires low-latency, dedicated container clusters (EKS) that remain continuously active. 
<br/>Conversely, a churn prediction model that runs once a month to generate a report can be deployed using a Serverless function or a cheap, transient AWS Spot Instance, saving the company thousands of dollars annually.

---

## 4. Lab: Build Your First IaC Template

**Lab Objective:** Build Your First IaC Template – Create and apply a Terraform file to launch a small virtual environment on AWS. Learners practise automating infrastructure setup to ensure consistency and reproducibility.

> [!NOTE]
>
> [Lab: Build Your First IaC Template](https://git.generalassemb.ly/ai-systems-engineering-reliability/lab-2-build-your-first-iac-template)
> 
> **Note**: Please refer to the dedicated [Lab Guide](https://git.generalassemb.ly/ai-systems-engineering-reliability/lab-2-build-your-first-iac-template)
 for full instructions, architectural constraints, and deliverables.

**Tools Required:**

* Terraform (open-source)
* GitHub
* AWS Free Tier Account

---

## 5. Wrap-Up and Reflection

**Reflection Questions:**

1. How does using Infrastructure as Code (IaC) mitigate the "it works on my machine" problem when deploying AI models?
2. Looking at your current organization, can you identify an AI or data workload that is over-provisioned and could benefit from a serverless architecture?

---

## 6. Resources

* [Terraform by HashiCorp - Getting Started](https://developer.hashicorp.com/terraform/intro)
* [AWS Architecture Center - Machine Learning](https://aws.amazon.com/architecture/machine-learning/)
* [Introduction to AWS Free Tier](https://aws.amazon.com/free/)
