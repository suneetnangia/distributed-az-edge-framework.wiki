Guiding principle for workload deployment is to avoid multiple planes i.e. when edge workloads are deployed on K8s, they must follow K8s native way of deployment and avoid any additional deployment channel/plane.

A related aspect of deployment plane is called service composition, it allows us to configure multiple edge compute modules with their respective configurations and define how they interact with each other to form a business service/function.

Another important factor which also plays role here is called desired state and its drift management. We would like to ensure once the configuration of the edge workload is defined (in cloud/locally), it is maintained on the cluster. 
Azure Arc's Flux operator could be one of the solution options for remote deployments and drift management. Arc provides the following benefits:
1. Remote management plane for both edge workloads and K8s cluster.
2. Outbound only connection from K8s to reduce surface attack area.
3. Access to K8s cluster in offline mode via industry standard tools like Helm.

Questions:
1. Should base platform be installed as K8s [cluster extension](https://docs.microsoft.com/en-us/azure/azure-arc/kubernetes/conceptual-extensions) (Arc) eventually? even if it may start as independent helm chart initially. 