# Instructor Guide: Cloud Environments and Infrastructure Basics

## Module Overview
In this module, students explore how cloud platforms support scalable AI applications and distributed workloads. They will gain practical experience provisioning and managing resources using AWS free-tier services, moving from local experimentation to scalable infrastructure using Infrastructure as Code (IaC).

## Learning Objectives
By the end of this session, students will be able to:
* Identify the role of cloud infrastructure in supporting AI workloads.
* Configure cloud resources using AWS to host and manage AI services.
* Evaluate different deployment environments for scalability and cost-effectiveness.

## Session Pacing Guide (120 Minutes total)

| Duration | Segment | Instructor Action |
| :--- | :--- | :--- |
| **10 min** | **Introduction & Module Overview** | Define the shift from local Jupyter notebooks to cloud environments. Briefly outline the session goals. |
| **25 min** | **The Role of Cloud Infrastructure in AI** | Discuss compute requirements for different phases of the ML workflow (e.g., Model Selection & Training vs. Deployment & Monitoring). |
| **30 min** | **Configuring Resources with IaC** | Live demo of Terraform. Show how a `.tf` file translates to AWS resources. Emphasize reproducibility and version control. |
| **15 min** | **Evaluating Deployment Environments** | Compare Serverless, Containers, and Dedicated Instances. Map these to specific business constraints. |
| **60 min** | **Lab: Build Your First IaC Template** | Facilitate the lab. Circulate to help students authenticate with AWS and run `terraform apply`. |
| **5 min** | **Wrap-Up & Reflection** | Debrief the lab and ensure students run `terraform destroy` to avoid unexpected cloud costs. |

---

## Delivery Notes & Teaching Tips

### 1. The Role of Cloud Infrastructure in AI Workloads
* **The "Renting the Factory" Analogy:** Explain cloud computing not as "someone else's computer," but as renting specialized factory equipment (GPUs/TPUs) precisely when needed.
* **Aligning with the ML Workflow:** Remind students that different stages of the five distinct, iterative phases of the industrial AI/ML workflow demand vastly different infrastructure. Data Preprocessing might need high memory, while Model Training needs heavy GPU compute, and Serving needs low latency.
* **Visual Aid:**  Use this to show the separation between storage (S3), compute (EC2), and managed ML services (SageMaker). 

### 2. Configuring Resources with IaC (Terraform)
* **Live Demo:** Do not rely on slides here. Open VS Code and write a simple Terraform file live. 
* **The "Hacker" Moment:** Run `terraform plan` to show what *will* happen, then `terraform apply`. Show the AWS console updating in real-time. Immediately run `terraform destroy` to show how easily the infrastructure is torn down.
* **AI Integration Tip:** Encourage students to take a snippet of Terraform code from a slide and ask their AI: *"Describe the step-by-step process Terraform takes to deploy this specific code snippet into AWS."*

### 3. Evaluating Deployment Environments
* **Concept Check:** Evaluating business problems to correctly classify them and choose the appropriate modern solution is critical here. Beginners often think everything needs a dedicated GPU. 
* **Decision Matrix:** Draw this decision tree on the board:



```mermaid
graph TD;
    A[Is inference continuous or sporadic?] -->|Sporadic / Event-Driven| B[Serverless Functions AWS Lambda];
    A -->|Continuous / High Traffic| C[Does it require custom GPU hardware?];
    C -->|Yes| D[Dedicated Compute AWS EC2 / SageMaker];
    C -->|No| E[Container Orchestration AWS EKS / ECS];

```

---

## Lab Guide: Build Your First IaC Template

**Lab Objective:** Create and apply a Terraform file to launch a small virtual environment on AWS. Learners practise automating infrastructure setup to ensure consistency and reproducibility.

### Setup

* Ensure all students have an AWS Free Tier account created beforehand.
* Ensure Terraform and the AWS CLI are installed on their local machines.
* Provide the starter `main.tf` file via GitHub.

### Common Student Issues & Solutions

| *Issue* |*Solution* |
|---|---|
|`AccessDenied` errors when running `terraform apply`.|Students likely haven't configured their AWS CLI credentials correctly. <br/><br/>Have them run `aws configure` and input their Access Key and Secret Key.|
|The Terraform state file gets locked or out of sync.|Explain the concept of `terraform.tfstate`. <br/><br/>If they manually deleted the EC2 instance in the AWS console instead of using Terraform, show them how Terraform handles drift during the next `apply`.|
|AI Hallucinations for Terraform syntax.|Terraform updates its AWS provider frequently. <br/><br/>If the AI gives a complex or weird answer for a configuration block, teach students to cross-reference. <br/><br/>"Ask the AI: *'Are you sure? Can you verify that against the latest HashiCorp AWS provider documentation?'*"|



### Debrief Questions

At the end of the lab, ask:

1. "Why is committing your `.tfstate` file to a public GitHub repository a massive security risk?"
2. "How would you modify your template to deploy three identical servers instead of one?"

---

## Resources for the Instructor

* **Reference:** [Terraform AWS Provider Documentation](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
* **Reference:** [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/)
* **AI Prompt Bank:** Keep these handy to share with students who are stuck:
* *"Explain the difference between Terraform 'plan' and 'apply' to a junior developer."*
* *"I see an 'AuthFailure' error in my AWS CLI terminal. What are the most common reasons for this?"*

