Depending upon the context, there is a possibility of deploying the solution in different ways.

## Release Deployment
This deploys the pre-built components from the latest release of the solution. It is assumed in that user will have the core infrastructure ready to deploy the solution components, this core infrastructure includes:

1. Kubernetes Cluster
2. Installed Kubectl and Helm clients, connected to the Kubernetes cluster.

We deploy the solution as Helm chart package which is available under [releases](https://github.com/suneetnangia/distributed-az-edge-framework/releases) and makes use of the following artifacts:

1. Publicly available pre-built Docker images for edge modules/pods.
2. Arc's Kubernetes bootstrap to connect Kubernetes to Azure Arc control plane for remote management.

## Development Environment Deployment


## In Azure:

### On AKS
#### From GitHub
#### From Helm and CLI
Steps:

## In Customer's Kubernetes:

### From Helm