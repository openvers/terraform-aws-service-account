<p float="left">
  <img id="b-0" src="https://img.shields.io/badge/terraform-%235835CC.svg?style=for-the-badge&logo=terraform&logoColor=white" height="25px"/>
  <img id="b-1" src="https://img.shields.io/badge/Amazon_AWS-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white" height="25px"/>
<<<<<<< HEAD
  <img id="b-2" src="https://img.shields.io/github/actions/workflow/status/openvers/terraform-aws-service-account/tf-integration-test.yml?style=flat&logo=github&label=CD%20(November%202026)" height="25px"/>
=======
  <img id="b-2" src="https://img.shields.io/github/actions/workflow/status/sim-parables/terraform-aws-service-account/tf-integration-test.yml?style=flat&logo=github&label=CD%20(November%202026)" height="25px"/>
>>>>>>> bfacf2d85ab4620b7a8e6736e4ec75a35c0c4495
</p>

# Terraform AWS Service Principal

## Overview

This repository provides a modular, production-ready Terraform implementation for provisioning security best practices for AWS Service Principal provisioning. It includes:
- Service Principal Creation
- IAM Group and Role configuration
- OIDC Federated access to Github Repository

The modules are designed for flexibility and can be used for both development and production environments.

## Module Structure

- `modules/identify_federation/` – OIDC Federated Workflow access from Github Repository to AWS

---

## Usage

```hcl
module "aws_service_account" {
  source = "../"

  service_account_name = "my-service-account"
  service_account_path = "my-org-team"

  providers = {
    aws.accountgen = aws.accountgen
  }
}

provider "aws" {
  alias = "auth_session"

  access_key = module.aws_service_account.access_id
  secret_key = module.aws_service_account.access_token
}

module "aws_identity_federation" {
  source     = "../modules/identity_federation"
  depends_on = [ module.aws_service_account ]

  assume_role_policies  = local.assume_role_policies
  service_account_group = module.aws_service_account.group_name

  providers = {
    aws.auth_session = aws.auth_session
  }
}
```

## Testing

A test harness is provided in the `test/` directory. It includes:
- Service account and OIDC federation setup
- Output variables for integration with CI/CD pipelines

Validate Github Workflows locally with [Nekto's Act](https://nektosact.com/introduction.html). More info found in the Github Repo [https://github.com/nektos/act](https://github.com/nektos/act).

### Prerequisits

```bash

# [TODO] Remainig Under Construction (AWS portal steps/ equiv. CLI commands)
# [TODO] Add the AWSReservedSSO_AdministratorAccess to the Assume Role supplied in <service-principal-arn>

cat << 'EOF' > ~/creds/aws.secrets.envrc
SERVICE_PRINCIPAL_ROLE_ARN="<service-principal-arn>"

AWS_CREDS=$(
  aws sts assume-role \
    --role-arn "${SERVICE_PRINCIPAL_ROLE_ARN}" \
    --role-session-name "terraform-developer-session"
)

export AWS_CLIENT_ID=$(echo $AWS_CREDS | jq -r '.Credentials.AccessKeyId')
export AWS_CLIENT_SECRET=$(echo $AWS_CREDS | jq -r '.Credentials.SecretAccessKey')
export AWS_SESSION_TOKEN=$(echo $AWS_CREDS | jq -r '.Credentials.SessionToken')

export AWS_OIDC_PROVIDER_ARN=$(aws iam list-open-id-connect-providers --query 'OpenIDConnectProviderList[0].Arn' --output text)
export TF_VAR_OIDC_PROVIDER_ARN=$AWS_OIDC_PROVIDER_ARN

export TF_API_TOKEN=$(cat ~/.terraform.d/credentials.tfrc.json | jq -r '.credentials."app.terraform.io".token')
EOF
```

### Local Deployment Testing

```bash
aws sso login
terraform login app.terraform.io

terraform -chdir=test init
terraform -chdir=test plan
terraform -chdir=test apply -auto-approve
terraform -chdir=test destroy -auto-approve
```

### Manual Dispatch Testing

```bash
# Try the Terraform Read job first
act -j terraform-dispatch-plan \
  -e .github/local.json \
  -s AWS_CLIENT_ID \
  -s AWS_CLIENT_SECRET \
  -s AWS_SESSION_TOKEN \
  -s AWS_REGION \
  -s AWS_OIDC_PROVIDER_ARN \
  -s TF_VAR_OIDC_PROVIDER_ARN \
  -s TF_API_TOKEN \
  --remote-name $(git remote show)

act -j terraform-dispatch-apply \
  -e .github/local.json \
  -e .github/local.json \
  -s AWS_CLIENT_ID \
  -s AWS_CLIENT_SECRET \
  -s AWS_SESSION_TOKEN \
  -s AWS_REGION \
  -s AWS_OIDC_PROVIDER_ARN \
  -s TF_VAR_OIDC_PROVIDER_ARN \
  -s TF_API_TOKEN \
  --remote-name $(git remote show)

act -j terraform-dispatch-destroy \
  -e .github/local.json \
  -s AWS_CLIENT_ID \
  -s AWS_CLIENT_SECRET \
  -s AWS_SESSION_TOKEN \
  -s AWS_REGION \
  -s AWS_OIDC_PROVIDER_ARN \
  -s TF_VAR_OIDC_PROVIDER_ARN \
  -s TF_API_TOKEN \
  --remote-name $(git remote show)
```

### Integration Testing

```bash
# Create an artifact location to upload/download between steps locally
mkdir /tmp/artifacts

# Run the full Integration test with
act -j terraform-integration-destroy \
  -e .github/local.json \
  -s AWS_CLIENT_ID \
  -s AWS_CLIENT_SECRET \
  -s AWS_SESSION_TOKEN \
  -s AWS_REGION \
  -s AWS_OIDC_PROVIDER_ARN \
  -s TF_VAR_OIDC_PROVIDER_ARN \
  -s TF_API_TOKEN \
  --remote-name $(git remote show) \
  --artifact-server-path /tmp/artifacts
```

### Unit Testing

```bash
source_env_if_exists test/.envrc

act -j terraform-unit-tests \
    -e .github/local.json \
    -s AWS_REGION \
    -s AWS_OIDC_PROVIDER_ARN \
    -s TF_VAR_OIDC_PROVIDER_ARN \
    --remote-name $(git remote show)
```