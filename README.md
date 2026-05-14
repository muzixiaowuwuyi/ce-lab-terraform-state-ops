# Lab M4.04 - State Management & Operations

## 📌 Project Overview
This repository contains the results of Lab M4.04, focusing on **Terraform State Management**. The objective of this lab was to master the lifecycle of the Terraform state file, including resource importing, drift reconciliation, and surgical state operations.

## 🛠 Operations Practiced

### 1. State Inspection
Understanding what Terraform "thinks" about the current infrastructure.
* `terraform state list`: Provided a quick inventory of all managed resources.
* `terraform state show <resource_address>`: Inspected specific attributes of S3 buckets (e.g., ARN, region, tags).
* `terraform show -json`: Analyzed the state structure in JSON format to understand how metadata is stored.

### 2. Resource Import
Integrating pre-existing cloud resources into Terraform management.
* **Process**: 
    1. Created an S3 bucket (`state-ops-unmanaged-gzli`) via AWS CLI.
    2. Defined the resource block in `main.tf`.
    3. Executed `terraform import aws_s3_bucket.imported state-ops-unmanaged-gzli`.
* **Key Takeaway**: Import syncs the **State**, but the user must manually write the **Configuration** to match.

### 3. State Drift Handling
Identifying and fixing manual changes made outside of Terraform.
* **Scenario**: Manually modified S3 tags via CLI.
* **Tools**: Used `terraform plan` to detect the "Drift" and `terraform apply` to reconcile the infrastructure back to the desired configuration.
* **Concept**: Practice of **Reconciliation**—ensuring the "Real World" matches the "Defined Code".

### 4. Resource Movement (State Refactoring)
Renaming resources without destroying them.
* **Process**: Used `terraform state mv` to change the logical name from `example1` to `primary`.
* **Learning**: Crucial for refactoring code. Misconfiguring the physical `bucket` name during this process taught the difference between **Logical Address** and **Physical ID**.

### 5. Resource Removal
Decoupling resources from Terraform without deletion.
* **Process**: Used `terraform state rm aws_s3_bucket.example2`.
* **Result**: The resource block was deleted from code and state, but the S3 bucket remained alive in AWS.

### 6. State Locking & Troubleshooting
Handling concurrent access and stuck locks.
* **Simulated Conflict**: Attempted to run `plan` in Terminal B while `apply` was pending in Terminal A.
* **Resolution**: Identified the Lock ID from the error message and practiced `terraform force-unlock <LOCK_ID>`.

## 💡 Key Learnings & Safety Tips
* **State is the Truth**: Terraform cannot manage what it cannot remember.
* **Immutable Attributes**: Changing physical IDs (like bucket names) forces a `destroy` and `create`.
* **Backups are Mandatory**: Always export state using `terraform state pull` before performing `mv` or `rm` operations.
* **Locking Protection**: The `.terraform.tfstate.lock.info` file prevents state corruption during team collaboration.
