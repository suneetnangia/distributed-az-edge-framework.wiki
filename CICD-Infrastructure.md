[To Be Fully Automated]

Use the following steps to create AKS cluster:

1. Create AKS cluster in Azure.
2. Enable Azure ARC integration with it as described [here](https://docs.microsoft.com/en-us/azure/azure-arc/kubernetes/quickstart-connect-cluster?tabs=azure-cli).
3. [Install Dapr](https://docs.dapr.io/operations/hosting/kubernetes/kubernetes-deploy/#install-with-helm-advanced) as prerequisite on AKS, you can either use ARC for it or direct connectivity.
4. [Install Redis](https://docs.dapr.io/getting-started/configure-state-pubsub/#create-a-redis-store)
4. Create namespace in AKS called "iot-edge-accelerator" and create a secret in it called "iothub-integration-module-secret-seed" with the text below:
> > iothubIntegrationModuleDevicePrimaryKey: "<device connection string>"
5. Create Flux v2 configuration on AKS cluster, [Flux v2 on Azure ARC](https://github.com/Azure/azure-arc-kubernetes-preview) is in private preview currently but soon will be public previewed. Use the following steps to create Flux v2 extension on AKS and flux configuration:
> > `az k8s-configuration flux create -g <resource group of AKS> -c <AKS cluster name> -t connectedClusters -n edge-framework-ci-config --namespace edge-framework-ci-ns --scope cluster -u https://github.com/suneetnangia/distributed-az-edge-framework --branch main --kustomization name=flux-kustomization prune=true path=/deployment/flux`