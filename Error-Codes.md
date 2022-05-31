## AppBuilder-Infrastructure-EKSFailed

The script running `eksctl` failed to create the EKS cluster. There are many reasons why `eksctl` might fail, and the exact cause is likely to be found in the Octopus task verbose logs.

Common issues relate to AWS permissions. The `eksctl` tool lists the [minimum permissions required to deploy a cluster in their documentation](https://eksctl.io/usage/minimum-iam-policies/), so ensure the account associated with the AWS access key entered in the App Builder wizard have these permissions.

A sample IAM policy can be found [here](https://github.com/OctopusSamples/content-team-apps/wiki/App-Builder-Sample-IAM-Policy).

You may also find that certain regions don't have capacity to create a new cluster. Errors like `Cannot create cluster 'app-builder-mcasperson-development' because us-east-1e, the targeted availability zone, does not currently have sufficient capacity to support the cluster` can be resolved by creating the cluster in a different region.

Once the AWS account has been updated with the correct permissions, [manually rerun](https://docs.github.com/en/actions/managing-workflow-runs/manually-running-a-workflow) the Octopus deployment project.

## AppBuilder-Infrastructure-S3Failed

The GitHub Actions workflow failed to create an S3 bucket to hold the Terraform state files. This is likely due to AWS IAM permissions errors. See the [AWS documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/create-bucket-overview.html) for more details on the permissions required to create an S3 bucket.

A sample IAM policy can be found [here](https://github.com/OctopusSamples/content-team-apps/wiki/App-Builder-Sample-IAM-Policy).

Once the AWS account has been updated with the correct permissions, [manually rerun](https://docs.github.com/en/actions/managing-workflow-runs/manually-running-a-workflow) the GitHub Actions workflow.

## AppBuilder-Infrastructure-ECRFailed

The GitHub Actions workflow failed to create an ECR repository. This is likely due to AWS IAM permissions errors. See the [AWS documentation](https://docs.aws.amazon.com/AmazonECR/latest/userguide/repository-create.html) for more information on creating ECR repository.

A sample IAM policy can be found [here](https://github.com/OctopusSamples/content-team-apps/wiki/App-Builder-Sample-IAM-Policy).

Once the AWS account has been updated with the correct permissions, [manually rerun](https://docs.github.com/en/actions/managing-workflow-runs/manually-running-a-workflow) the GitHub Actions workflow.

## AppBuilder-Infrastructure-OctopusSpaceFailed

The GitHub Actions workflow failed to create an Octopus space. This is likely due to Octopus permissions errors. Ensure the account associated with the API key entered in the App Builder wizard must have the **CreateSpace** permission. 

If you see the error `octopus deploy api returned an error on endpoint ***/api`, ensure the API key is valid and has not expired. 

To update the API key, generate a new one and copy it into the `OCTOPUS_APIKEY` GitHub Actions secret.

Once the Octopus account has been updated with the correct permissions, or a new key has been saved into GitHub Actions, [manually rerun](https://docs.github.com/en/actions/managing-workflow-runs/manually-running-a-workflow) the GitHub Actions workflow.

## AppBuilder-Infrastructure-OctopusProjectFailed

The GitHub Actions workflow failed to populate an Octopus space. This may be an issue with the [Octopus Terraform provider](https://registry.terraform.io/providers/OctopusDeployLabs/octopusdeploy/latest/docs).

## AppBuilder-Infrastructure-OctopusSharedResourceFailed

The GitHub Actions workflow failed to populate an Octopus space. This may be an issue with the [Octopus Terraform provider](https://registry.terraform.io/providers/OctopusDeployLabs/octopusdeploy/latest/docs).

## AppBuilder-Infrastructure-ECSResourceLookupFailed

In order to deploy the ECS service, we must know the subnets and security groups associated with the ECS cluster created with `esc-cli` using the instructions at https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ecs-cli-tutorial-fargate.html.

This error indicates that one or more of those resources could not be found. Possible causes are:

* The resources were deleted.
* The AWS account does not have the correct permissions to list subnets, vpcs, or security groups.
* The tags that were expected to be found on these resources (specifically the `tag:aws:cloudformation:stack-name` tag) were deleted.

You may try deleting the ECS cluster with the `ecs-cli down` command and rebuild the cluster by rerunning the `Create ECS Cluster
` project.

## AppBuilder-Infrastructure-ECSFailed

This error indicates that the ECS cluster was not successfully created. You can find more details in the Octopus verbose logs.

### Permissions

The likely cause is permissions issues. Ensure the user associated with the AWS access key has permission to create a new cluster with `ecs-cli`. The required permissions are documented [here](https://github.com/OctopusSamples/content-team-apps/wiki/App-Builder-ECS-Sample-Policy).

The ECS cluster is created via CloudFormation. You may be able to find more information  about why the cluster failed in the CloudFormation events. In the screenshot below you can see an example where the cluster failed due to insufficient permissions:

![image](https://user-images.githubusercontent.com/160104/161639829-93893d98-2097-448b-bfd2-2e0aff889982.png)

### Custom or orphaned cluster

You may also encounter this error if the ECS cluster the `ECS Cluster` project expects to find was created manually without the `ecs-cli` tool, or if the CloudFormation stack that originally created the cluster did not delete successfully.

Octopus Workflow Builder expects to find subnets and VPCs with tags assigned by `ecs-cli` as it creates a new cluster. These tags are not available if the cluster was manually created. 

The subnet and VPC may also not be available if the CloudFormation stack created by `ecs-cli` was deleted, but the delete process did not successfully remove the ECS cluster. This leaves the cluster in place, meaning the `ECS Cluster` project assumes that the associated VPC and subnets are also available when they may not be.
