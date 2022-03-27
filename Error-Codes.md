## AppBuilder-Infrastructure-EKSFailed

The script running `eksctl` failed to create the EKS cluster. There are many reasons why `eksctl` might fail, and the exact cause is likely to be found in the Octopus task verbose logs.

Common issues relate to AWS permissions. The `eksctl` tool lists the [minimum permissions required to deploy a cluster in their documentation](https://eksctl.io/usage/minimum-iam-policies/), so ensure the account associated with the AWS access key entered in the App Builder wizard have these permissions.