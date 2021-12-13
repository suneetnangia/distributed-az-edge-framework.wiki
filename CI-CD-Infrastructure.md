[To Be Fully Automated]

Prerequisites for deploying this accelerator on CI/CD AKS cluster:

1. Create an AKS cluster in Azure.
2. Enable Azure ARC integration on it as described [here](https://docs.microsoft.com/en-us/azure/azure-arc/kubernetes/quickstart-connect-cluster?tabs=azure-cli).
3. Install Dapr on AKS as described [here](https://docs.dapr.io/operations/hosting/kubernetes/kubernetes-deploy/#install-with-helm-advanced).
4. Install Redis on AKS as described [here](https://docs.dapr.io/getting-started/configure-state-pubsub/#create-a-redis-store).
5. Create a bootstrapping configuration on the cluster:

   1. Create a K8s secret as below:

      `kubectl create secret generic data-gateway-module-secrets-seed --from-file=dataGatewaySecrets=<path of file containing values.yaml text as below>`:

      \# Simulated Temperature Sensor module settings

      simulatedTemperatureSensorFeedIntervalInMilliseconds: 1000

      \# Data Gateway module settings

      dataGatewayModule:

         eventHubConnectionString: "replace_with_real_conn_string_at_deploy_time"

         storageAccountName: "replace_with_storage_account_name_at_deploy_time"

         storageAccountKey: "replace_with_storage_account_key_at_deploy_time"


6. Create Flux v2 extension AKS cluster, please note [Flux v2 on Azure ARC](https://github.com/Azure/azure-arc-kubernetes-preview) is in private preview currently. Use the following steps to create Flux v2 extension on AKS as part of flux CD configuration:

   `az k8s-configuration flux create -g <AKS Resource Group> -c <AKS cluster name> -t connectedClusters -n edge-framework-ci-config --namespace edge-framework-ci-ns --scope cluster -u https://github.com/suneetnangia/distributed-az-edge-framework --branch main --kustomization name=flux-kustomization prune=true path=/deployment/flux`