# SME Feedback: Cloud Environments and Infrastructure Basics
**Module:** Week 1, Class 2 — Cloud Environments and Infrastructure Basics  
**Reviewer:** Sumit Rahman  
**Documents Reviewed:** README.md (student-facing), Instructor Guide  

---

## Overall Assessment

This module is conceptually well-scoped and covers all three Competency Map learning objectives. The Terraform example is appropriate for a first exposure and the deployment environment decision tree is a strong pedagogical tool. However, there are significant practical gaps — most critically around setup instructions and pacing — that would make this lab difficult to deliver as written without substantial student frustration.

---

## 1. Alignment with Syllabus and Competency Map

| Learning Objective (Competency Map) | Covered in README? | Covered in Instructor Guide? | Notes |
|---|---|---|---|
| Identify the role of cloud infrastructure in supporting AI workloads | ✅ Yes | ✅ Yes | EC2 GPU example is concrete and effective |
| Configure cloud resources using AWS to host and manage AI services | ✅ Yes | ✅ Yes | Terraform HCL snippet is good; gaps noted below |
| Evaluate different deployment environments for scalability and cost-effectiveness | ✅ Yes | ✅ Yes | Decision tree is the strongest section |

**Verdict:** All three LOs are addressed and the coverage is proportionate.

---

## 2. README vs. Instructor Guide Consistency

**Issue 2.1 — Mermaid Diagrams Differ Between Documents**  
The README (Section 3) shows a decision tree beginning with *"Is inference continuous or sporadic?"* The Instructor Guide shows a different tree beginning with *"What is the traffic pattern?"* with slightly different branch labels. These diagrams are not equivalent — the README version tests for continuity first and has three terminal nodes; the Instructor Guide version tests for traffic pattern but uses the same three terminal options. One version should be canonical. Recommend the README version (more nuanced first branch) with the instructor guide using the identical diagram plus delivery annotations.

**Issue 2.2 — `terraform destroy` Is Only in the Instructor Guide**  
The instructor guide correctly flags this in the debrief ("ensure students run `terraform destroy`"). However, the student-facing README contains no mention of it whatsoever. Any student who completes the lab and closes their laptop without running `terraform destroy` may incur real AWS charges. This is a material omission from student-facing content.

---

## 3. Pacing Guide Alignment

The README pacing table allocates:

| Segment | Allocated in README | Expected per Pacing Guide |
|---|---|---|
| Lecture (total) | 85 min | 60 min |
| Lab | **30 min** | **60 min** |
| Wrap-up | 5 min | included in 60 min |

**This is the same structural error as Lesson 1.** The Pacing Guide is explicit: each class session is 60 minutes instruction + 60 minutes lab. The README is a 120-minute unified block that gives the lab only 30 minutes. Standing up Terraform, configuring AWS CLI credentials, writing a `.tf` file, running `terraform plan` and `terraform apply`, interpreting the output, and running `terraform destroy` cannot be done in 30 minutes by intermediate students who may be setting up Terraform for the first time.

**Recommendation:** Restructure the session breakdown table to reflect 60 min lecture / 60 min lab. The lab alone warrants the full 60 minutes.

---

## 4. Setup and Installation — Critical Gaps

This is the most operationally risky module in Unit 1. The following setup requirements are not documented anywhere in the student-facing README.:

| Requirement | Mentioned in README? | Notes |
|---|---|---|
| Install Terraform | ❌ No | Required tool; cross-platform install differs significantly |
| Install AWS CLI | ❌ No | Required for `aws configure`; only mentioned in the instructor guide |
| Run `aws configure` | ❌ No | Students cannot authenticate without this step |
| Create AWS IAM user with programmatic access | ❌ No | Without an IAM user with the right permissions, `terraform apply` will fail with `AccessDenied` |
| Install Git (for starter files) | ❌ No | Listed as a required tool but no install reference |

The course Technical Requirements document lists Terraform and Git as Day 1 tools but provides no course-level setup guide for them. Although, the lab README does provide the required instructions, the students are not expected to look at the lab before the lesson. Hence, I strongly recommend somehow taking care of the setup instruction in the lesson README as well.

---

## 5. Technical Accuracy Issues

**Issue 5.1 — Hardcoded AMI ID is Region-Specific**  
The Terraform snippet uses `ami = "ami-0c55b159cbfafe1f0"`, which is the Amazon Linux 2 AMI for `us-east-1` only. Students in other regions (or using `us-east-2`, `eu-west-1`, etc.) will receive an `InvalidAMIID.NotFound` error. Either:
- Add a comment explicitly warning students to look up the correct AMI for their region, or
- Use a Terraform `data` source to dynamically fetch the latest Amazon Linux 2 AMI:

```hcl
data "aws_ami" "amazon_linux_2" {
  most_recent = true
  owners      = ["amazon"]
  filter {
    name   = "name"
    values = ["amzn2-ami-hvm-*-x86_64-gp2"]
  }
}

resource "aws_instance" "ml_inference_server" {
  ami           = data.aws_ami.amazon_linux_2.id
  instance_type = "t2.micro"
}
```

The `data` source approach is production-grade and worth teaching. The hardcoded AMI is a common beginner trap that should be explicitly addressed.

**Issue 5.2 — No `.gitignore` Guidance**  
The instructor guide debrief asks students: *"Why is committing your `.tfstate` file to a public GitHub repository a massive security risk?"* This is a great question. However, without a provided `.gitignore`, students who do `git init` in their lab directory and push to GitHub may accidentally commit their `terraform.tfstate` file (which contains AWS credentials in plaintext) and the entire `.terraform/` directory (which is large and should never be committed). A `.gitignore` file should be provided as a starter file.

**Issue 5.3 — No State Backend Discussion**  
The module does not mention remote state backends (e.g., S3 + DynamoDB state locking). For a first IaC lab this is acceptable, but the instructor guide should note that local state (`terraform.tfstate`) is for learning only and that teams use remote backends in production. This sets expectations correctly.

---

## 6. Coding Examples — Sufficiency for the Lab

The lecture contains one Terraform HCL snippet defining a single `aws_instance` resource. This is sufficient for students to understand syntax but leaves several gaps relative to a complete working lab:

- No `variables.tf` pattern shown — students have no reference for parameterising their templates
- No `outputs.tf` shown — students don't know how to retrieve the public IP of the instance after `apply`
- No `aws_security_group` resource shown — without a security group, students cannot connect to their instance
- No `aws_s3_bucket` resource shown — the Competency Map scenario involves S3 for data storage, yet S3 is only mentioned conceptually

**Recommendation:** The README should include a second, slightly expanded Terraform snippet showing at minimum a security group resource and an `output` block. This directly scaffolds the lab tasks.

---

## 7. Notebook Format Applicability

This is the first lab in the course where a Jupyter notebook is **not the primary format**. Terraform infrastructure work is done through `.tf` files and the terminal, not a notebook. The lab should clearly state this and explain why. A Python notebook remains appropriate for the analytical portion of the lab (cost comparison analysis), but the core Terraform tasks should use `.tf` files.

The lab materials produced alongside this feedback reflect this hybrid approach: Terraform tasks use `.tf` starter and solution files; cost analysis uses a notebook.

---

## Summary of Action Items

| Priority | Issue | Owner |
|---|---|---|
| High | Restructure session breakdown to 60-min lecture / 60-min lab | Content Author |
| High | Add Terraform + AWS CLI + IAM setup instructions to lab README | Content Author |
| High | Add `terraform destroy` warning to student-facing README | Content Author |
| High | Replace hardcoded AMI ID with dynamic `data` source or add region caveat | Content Author |
| High | Provide starter `.tf` files directly (no external repository reference) | Content Author |
| Medium | Canonicalise the Mermaid decision tree across README and instructor guide | Content Author |
| Medium | Add `.gitignore` starter file covering `.terraform/`, `*.tfstate`, `*.tfstate.backup` | Content Author |
| Medium | Add `variables.tf` and `outputs.tf` examples to the lecture README | Content Author |
| Medium | Add `terraform destroy` guidance to student README (cost risk) | Content Author |
| Low | Add note that local state is for learning; mention remote backends exist | Content Author |
