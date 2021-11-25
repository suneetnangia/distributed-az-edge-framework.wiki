This section discusses the options for application deployment and edge service composition aspects of the solution.

There are a few guiding principles which we want to keep in mind here:
1. Edge workload deployment should avoid multiple planes i.e. when edge workloads are deployed on K8s, they must follow K8s native way of deployment and avoid any additional deployment channel/plane.
2. Make use of already adopted service composition language and avoid overhead of learning and managing a new Domain Specific Language (DSL).

Service composition allows us to configure multiple edge compute modules with their respective configurations and define how they interact with each other to form a business service/function.

Questions:
1. Should base platform be installed as K8s [cluster extension](https://docs.microsoft.com/en-us/azure/azure-arc/kubernetes/conceptual-extensions) (Arc) eventually? even if it may start as independent helm chart initially. 