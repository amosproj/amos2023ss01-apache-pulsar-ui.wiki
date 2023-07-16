## Frontend

The following diagram shows the architecture of the Frontend of our application.

<p align="center">
<img width="579" alt="frontend-architecture" src="https://github.com/amosproj/amos2023ss01-apache-pulsar-ui/assets/52439236/8fbaf002-3f00-4213-8a21-12b76252a082">
</p>



### Store

Under the hood, we use Redux for state management. It means that we have a single store for the whole app and every part of it can access (and modify) any data. That provides us with a single source of truth which is one of the three fundamental principles of Redux.

### Reducer

Reducers are functions that describe how the state should be modified as a result of the action. There is just one reducer associated with the store but multiple reducers can be combined into one. 


## Backend 

The following diagram shows the architecture of the backend of our application.

![Backend-Architecture](https://github.com/amosproj/amos2023ss01-apache-pulsar-ui/assets/61870854/4569921d-6a68-4681-b7a1-5b391b8e477d)


### Controller

The controller classes provide REST API endpoints for the frontend to send or receive data and in turn use different services to interact with Pulsar.

Our controllers are:

* ClusterController: 
  * Provides a list of all clusters in the instance with aggregated information about each cluster, e.g. the number of tenants.
  * Provides detailed information about a specified cluster.
* TenantController: 
  * Provides a list of all tenants across all clusters with aggregated information about each tenant, e.g. the number of namespaces.
  * Provides the option to filter for specified tenants.
  * Provides detailed information about a specified tenant.
* NamespaceController: 
  * Provides a list of all namespaces across all tenants with aggregated information about each namespace, e.g. the number of topics.
  * Provides the option to filter for specified tenants and namespaces.
  * Provides detailed information about a specified namespace.
* TopicController: 
  * Provides a list of all topics across all namespaces with general information about each topic, e.g. the subscriptions.
  * Provides the option to filter foe specified tenants, namespaces, topics, producer and subscriptions.
  * Provides detailed information about a specified topic.
  * Provides detailed information about a specified subscription.
  * Provides detailed information about a specified producer.
  * Provides detailed information about a specified consumer.
* MessageController:
  * Provides a list of a specified amount of messages of a given topic, producer or subscription.
* CacheController: 
  * Allows flushing the cache.

### Services 

The services are an abstraction called by the controllers to provide them with the requested information of the Pulsar instance. 
They use the Pulsar Admin Java API to communicate with the Pulsar instance.

### DTOs

We map the information returned by the Pulsar Admin Java API to custom DTOs to structure and filter the information in a way that makes it easier for the Frontend to process. Since we don't have a lot of domain logic in the services, we also use them in the service-layer to avoid duplication.