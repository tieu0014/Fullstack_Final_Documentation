# Fullstack Final Documentation - Best Buy
## Student Information
- **Name:** Eric Tieu
- **Student ID:** 041273376
- **Course:** CST8915 - Fall 2026

# Demo Video
- **Video Demo:** [https://youtu.be/vFYHlaLa8MA]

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
All services in the table above are modified from the following table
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
Added `"net/url"` for:<br>
Added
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

# Pricing

# Deployment

# Code Used & Changed
