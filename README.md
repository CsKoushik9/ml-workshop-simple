<img align="center" src="../appstorelogo.png">

---

# MLOps Workshop (2 Hours)

A beginner-friendly, hands-on workshop for audience with little to no AWS experience. You'll learn the core concepts of MLOps by training, deploying, and testing a machine learning model on Amazon SageMaker — no CloudFormation, no CI/CD pipelines, just the fundamentals.

---

## What You'll Learn

- What MLOps is and why it matters
- How to use Amazon SageMaker to train a model
- How to deploy a model as a real-time endpoint
- How to invoke and test a deployed model
- How to monitor model performance with CloudWatch
- Best practices for cleaning up cloud resources

---

## Prerequisites

- An AWS account (resources used are eligible for the [AWS Free Tier](https://aws.amazon.com/free/) if your account is less than 12 months old)
- Basic Python knowledge
- Familiarity with Jupyter Notebooks (helpful but not required)

**No prior AWS experience is needed.** The workshop walks you through everything step by step.

> **Cost Warning**: If your account is older than 12 months, you may incur a small charge (typically < $1 if you clean up promptly).

---

## Workshop Structure (~2 hours)

| Time | Lab | Description |
|------|-----|-------------|
| 0:00 – 0:15 | Introduction | What is MLOps? Why does it matter? |
| 0:15 – 1:00 | Lab 1 | Train, deploy, and test a model on SageMaker |
| 1:00 – 1:10 | Break | |
| 1:10 – 1:50 | Lab 2 | Monitor your endpoint and run a simple load test |
| 1:50 – 2:00 | Cleanup & Wrap-up | Delete resources and recap |

---

## Getting Started

### Step 1: Open SageMaker Studio / Notebook Instance

1. Log in to the [AWS Console](https://console.aws.amazon.com/)
2. Navigate to **Amazon SageMaker** (search for it in the top bar)
3. In the left sidebar, click **Notebook instances**
4. Click **Create notebook instance**
   - Name: `mlops-workshop`
   - Instance type: `ml.t3.medium`
   - IAM role: Create a new role → select "Any S3 bucket" → Create role
5. Click **Create notebook instance**
6. Wait for the status to become **InService**, then click **Open Jupyter**

### Step 2: Upload the Lab Notebooks

1. Download the two notebooks from the `simple-workshop/lab/` folder in this repo
2. In Jupyter, click **Upload** and upload both notebooks
3. Start with `lab1_Train_Deploy_Test.ipynb`

---

## Lab Descriptions

### Lab 1 — Train, Deploy, and Test a Model

You'll use the classic Iris dataset and SageMaker's built-in XGBoost algorithm to:
- Explore and visualize the data
- Prepare training data and upload it to S3
- Train a model using SageMaker Training Jobs
- Deploy the model to a real-time endpoint
- Send test predictions and evaluate accuracy

### Lab 2 — Monitor and Load Test Your Endpoint

You'll learn how to:
- View endpoint metrics in Amazon CloudWatch
- Send a burst of requests to simulate traffic
- Observe latency and invocation metrics
- Understand when and why autoscaling matters

---

## Cleaning Up

**Important:** Always clean up after the workshop to avoid charges.

1. In SageMaker → **Endpoints**: Delete the endpoint created in Lab 1
2. In SageMaker → **Notebook instances**: Stop and delete `mlops-workshop`
3. In S3: Delete the bucket created during the labs (named `sagemaker-<region>-<account-id>`)

---

## License

This sample code is made available under a modified MIT license. See the LICENSE file.
