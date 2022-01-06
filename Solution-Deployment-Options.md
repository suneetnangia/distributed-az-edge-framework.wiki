Depending upon the context, there is a possibility of deploying the solution in different ways.

## Release Deployment
This deploys the pre-built components from the latest release of the solution in GitHub repo. 

### Hybrid Scenario
It is expected that user will have the core infrastructure ready to deploy the solution components, this core infrastructure includes:

1. Kubernetes Cluster
2. Installed Kubectl and Helm clients, connected to the Kubernetes cluster.

### Azure Only Scenario
It is expected that we will have the core infrastructure **created via pre-built scripts/packages** to deploy the solution components, this core infrastructure includes:

1. Kubernetes Cluster
2. Installed Kubectl and Helm clients, connected to the Kubernetes cluster.

### Shared between Hybrid and Azure Only Scenarios
We deploy the solution as Helm chart package which is available under [releases](https://github.com/suneetnangia/distributed-az-edge-framework/releases) and makes use of the following artifacts:

1. Publicly available pre-built Docker images for edge modules/pods.
2. Arc's Kubernetes bootstrap to connect Kubernetes to Azure Arc control plane for remote management.
3. Deployment of dependent Helm charts (Dapr and Redis).
4. Deployment of Azure artifacts/services which include:

   1. Azure Event Hub: to receive telemetry messages from edge modules/pods.
   2. Azure Storage Account: to store checkpoints for Event Hub receivers.
   3. Azure Container Registry: to store pre-built Docker images for edge modules/pods in private access mode.

Deployment of the above artifacts require multiple tools, this is where we can attempt to make use of [CNAB bundles and Porter](https://porter.sh/). Porter can package Helm charts, az cmds and other scripts to deploy the solution and its dependencies.

## Development Environment Deployment
This deployment option builds the codebase on local machine, creates Azure artifacts/services and deploys the binaries/configuration all in developer's subscription. Primary use case of this deployment model is to allow developers make changes to the code and test them in iterative manner. This is already developed and described [here](https://github.com/suneetnangia/distributed-az-edge-framework/blob/main/deployment/deploy-aks-dapr.md).

