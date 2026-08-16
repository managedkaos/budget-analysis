# Agent Instructions

## AWS Configuration

### 1. AWS MCP Installation

Before proceeding with any AWS-related tasks, ensure the AWS MCP (Model Context Protocol) is installed. If not already installed, run:

```bash
npm install -g @modelcontextprotocol/server-aws
```

or

```bash
pip install modelcontextprotocol-aws
```

depending on your environment.

### 2. AWS CLI Command Prefix

When running any AWS CLI commands, always use the following command prefix to ensure you're using the correct AWS profile for this project:

```bash
aws --profile=budget-analysis
```

**Example:**
```bash
aws --profile=budget-analysis s3 ls
aws --profile=budget-analysis ec2 describe-instances
aws --profile=budget-analysis ce get-cost-and-usage --time-period Start=2026-01-01,End=2026-12-31 --granularity DAILY --metrics "UnblendedCost"
```

This ensures all AWS operations are performed using the `budget-analysis` profile credentials and configuration.
