# Fullstack Final Documentation - Best Buy
## Student Information
- **Name:** Eric Tieu
- **Student ID:** 041273376
- **Course:** CST8915 - Fall 2026

# Demo Video
- **Video Demo:** [https://youtu.be/a5eIaF1zb-M]

# Links to Services
| Service                         | Link                                                         | Description                         |
|---------------------------------|--------------------------------------------------------------|-------------------------------------|
| Store Front                     | https://github.com/tieu0014/Fullstack_Final_Store_Front      | Select products, place orders       |
| Order Service                   | https://github.com/tieu0014/Fullstack_Final_Order_Service    | Sends orders to queue               |
| Product Service                 | https://github.com/tieu0014/Fullstack_Final_Product_Service  | Serves products to store front      |
| Makeline Service                | https://github.com/tieu0014/Fullstack_Final_Makeline_Service | Processes orders from queu to DB    |
| Store Admin                     | https://github.com/tieu0014/Fullstack_Final_Store_Admin      | Complete orders, update products    |
| Stream Analytics (example only) | https://github.com/tieu0014/26F_CST8916_Assignment2          | Gets and presents user interactions |

# Architecture
![architecture](assets/BestBuy_Architecture.png)

# Design
Services are designed to work with different types with depending deployment files. In order service one implementation was complete for RabbitMQ but not Azure Service Bus. Makeline service it was able to interact with RabbitMQ or Azure Service Bus without any changes. This allows different functionalities of the entire application to be replaced with micro services. In the architecture above Azure Service Bus and Mongo DB were previously Kubernetes pods. These changes can be done because the application was designed to be loosely coupled using queues instead of having to wait for an entire order to be processed immediately by makeline service. It also means we can have multiple instances running of order service or makeline service and replace them while the application is still running. As long as the queue is up the order will be placed and processed by a makeline service that may currently be down<br>

Each service can be run on different machines in different locations, such as in Mexico and Canada. This is because they communicate with REST APIs sending data with HTTP requests. This is why we were are able to run Kubernetes and Azure services together.<br>

Also in the architecture above we can see that services were removed without impacting the application as a whole. Because each service was designed to not rely on another.

A separate demonstration for click analytics is shown, but is not implemented in this deployment. Using a service similar to this will allow managers to see which products are being clicked a lot, but maybe not actually being ordered. This will allow them to adjust prices.
## Azure Service Bus
To replace RabbitMQ this was the most similar Azure service. They communicate with a publish/subscribe model allowing order service to sent orders to the Azure service bus and have Makeline service complete these orders whenever an employee is able to process it. This also allows multiple instances of Makeline service to process orders removing the bottleneck of a single employee. Depending on how slowly these orders are processed we could use a storage, but considering this is meant for Best Buy we can assume orders will be processed almost instantly.

## Cosmos DB for Mongo DB
The service was designed for use with Cosmos DB nosql API as well. To preserve the flow of data and to allow easier migration of data we used the Mongo DB API.
<br>

# Pricing
As seen in the video using Azure Pricing Calculator we can estimate the cost of using this service and scale the estimate in real time. To process 10 000 orders per month our setup would likely be sufficient. Using Azure pricing calculator with better settings we can estimate it will be well under $500 a month with support.
<img width="1237" height="555" alt="image" src="https://github.com/user-attachments/assets/a5c07742-a966-4762-a61b-8a41b8cdc87a" />
<img width="1308" height="1195" alt="image" src="https://github.com/user-attachments/assets/ae53c0f1-cc73-404d-bf93-aebaa65df143" />
<img width="1282" height="1134" alt="image" src="https://github.com/user-attachments/assets/3a0ec6a6-f72f-4e4a-baac-4718c7709910" />
<img width="1244" height="139" alt="image" src="https://github.com/user-attachments/assets/09cbe281-1bb1-4a87-8eb5-9287c6de5f35" />

# Deployment
Services can be deployed to Kubernetes cluster with `all-in-one.yaml` in Deployment_Files
Must create Azure Services from architecture with environment variables from `all-in-one.yaml`. Fill out any secrets from created services in `secrets.yaml` file in the formate of `example_secret.yaml`.

# Code Used & Changed

All services in the table above are used or modified from the following table
| Service | Description | Github Repo | Docker Image |
| --- | --- | --- | --- |
| `store-front` | Web app for customers to place orders (Vue.js) | [store-front-L8](https://github.com/ramymohamed10/store-front-L8) | [ramymohamed/store-front:lab8](https://hub.docker.com/r/ramymohamed/store-front/tags?name=lab8) |
| `store-admin` | Web app used by store employees to view orders in queue and manage products (Vue.js) | [store-admin-L8](https://github.com/ramymohamed10/store-admin-L8) | [ramymohamed/store-admin:lab8](https://hub.docker.com/r/ramymohamed/store-admin/tags?name=lab8) |
| `order-service` | This service is used for placing orders (Javascript) | [order-service-L8](https://github.com/ramymohamed10/order-service-L8) | [ramymohamed/order-service:lab8](https://hub.docker.com/r/ramymohamed/order-service/tags?name=lab8) |
| `product-service` | This service is used to perform CRUD operations on products (Rust) | [product-service-L8](https://github.com/ramymohamed10/product-service-L8) | [ramymohamed/product-service:lab8](https://hub.docker.com/r/ramymohamed/product-service/tags?name=lab8) |
| `makeline-service` | This service handles processing orders from the queue and completing them (Golang) | [makeline-service-L8](https://github.com/ramymohamed10/makeline-service-L8) | [ramymohamed/makeline-service:lab8](https://hub.docker.com/r/ramymohamed/makeline-service/tags?name=lab8) |
| `ai-service` | Optional service for adding generative text and graphics creation (Python) | [ai-service-L8](https://github.com/ramymohamed10/ai-service-L8) | [ramymohamed/ai-service:lab8](https://hub.docker.com/r/ramymohamed/ai-service/tags?name=lab8) |
| `rabbitmq` | RabbitMQ for an order queue | [rabbitmq](https://github.com/docker-library/rabbitmq) | [rabbitmq:3-management](https://hub.docker.com/_/rabbitmq) |
| `mongodb` | MongoDB instance for persisted data | [mongodb](https://github.com/docker-library/mongo) | [mongo:8.0.38](https://hub.docker.com/_/mongo) |
| `virtual-customer` | Simulates order creation on a scheduled basis (Rust) | [virtual-customer-L8](https://github.com/ramymohamed10/virtual-customer-L8) | [ramymohamed/virtual-customer:lab8](https://hub.docker.com/r/ramymohamed/virtual-customer/tags?name=lab8) |
| `virtual-worker` | Simulates order completion on a scheduled basis (Rust) | [virtual-worker-L8](https://github.com/ramymohamed10/virtual-worker-L8) | [ramymohamed/virtual-worker:lab8](https://hub.docker.com/r/ramymohamed/virtual-worker/tags?name=lab8) |
## Specific Changes
### Store Front
Changed styling and logo in `src/components/TopNav.vue`
### Store Admin
Changed logo in `src/components/TopNav.vue`
### Order Service
Changed how data is processed in `plugins/messagequeue.js`. <br>
Added `const isServiceBus = host.endsWith('.servicebus.windows.net')` and `&& !isServiceBus` to check whether the environment variable in the deployment file is a service bus. Skips trying to publish to RabbitMQ if yes
```
module.exports = fp(async function (fastify) {
  fastify.decorate('sendMessage', async function (body) {
    const host = process.env.ORDER_QUEUE_HOSTNAME || process.env.AZURE_SERVICEBUS_FULLYQUALIFIEDNAMESPACE
    const isServiceBus = host.endsWith('.servicebus.windows.net')
    if (process.env.ORDER_QUEUE_USERNAME && process.env.ORDER_QUEUE_PASSWORD && !isServiceBus) {
      return publishToRabbitMQ(body)
    }
```
Changed `!==` in `(process.env.USE_WORKLOAD_IDENTITY_AUTH === 'true')` so if the environment variable is true then it enters the if statement.  Changed error message to notify the user that the authentication type is not supported in this service `throw new Error('Unsupported authentication type, not implemented')` 
```
    if (process.env.USE_WORKLOAD_IDENTITY_AUTH === 'true') {
      const { DefaultAzureCredential } = require('@azure/identity')
      throw new Error('Unsupported authentication type, not implemented')
    }
```
Added `const { AzureNamedKeyCredential } = require("@azure/core-auth")` for authentication type used in deployment to work. Added `const credential = new AzureNamedKeyCredential(process.env.ORDER_QUEUE_USERNAME, process.env.ORDER_QUEUE_PASSWORD);` Replaced the `DefaultAzureCredential` in `const client = new ServiceBusClient(host, credential)` with `credential`
```
    const { AzureNamedKeyCredential } = require("@azure/core-auth")
    const { ServiceBusClient } = require('@azure/service-bus')

    const credential = new AzureNamedKeyCredential(process.env.ORDER_QUEUE_USERNAME, process.env.ORDER_QUEUE_PASSWORD);
    const client = new ServiceBusClient(host, credential)
```

```
    try {
      const sender = client.createSender(process.env.ORDER_QUEUE_NAME)
      await sender.sendMessages({ body: body })
    } finally {
      await client.close()
    }
  })
}
```
### Makeline Service
Changes in `mongodb.go`
Added `"net/url"` for:<br>
```
insecure := false
		if u, err := url.Parse(mongoUri); err == nil {
			insecure = u.Query().Get("tlsAllowInvalidCertificates") == "true"
		}
```
and
```
SetTLSConfig(&tls.Config{InsecureSkipVerify: insecure})
```
to
```
{
		insecure := false
		if u, err := url.Parse(mongoUri); err == nil {
			insecure = u.Query().Get("tlsAllowInvalidCertificates") == "true"
		}
		clientOptions = options.Client().ApplyURI(mongoUri).
			SetAuth(options.Credential{
				AuthSource: mongoDb,
				Username:   mongoUser,
				Password:   mongoPassword,
			}).
			SetTLSConfig(&tls.Config{InsecureSkipVerify: insecure})
	}
```
to connect to the Cosmos DB for Mongo DB database.
### Product Service (unchanged)
