# SmartOrder

SmartOrder is an order processing backend built with Java 17, Spring Boot and Kafka. Its nine services coordinate an order from checkout to shipping. Each service reacts to events, so a failed payment can release reserved stock and a failed shipment can trigger a refund.

[Run locally](#run-locally) · [Try an order](#try-an-order) · [Event definitions](ecommerce-microservices/common-library/src/main/java/com/jadakeel/common/event) · [Tests](#testing)

## Follow an order through the system

The [gateway](ecommerce-microservices/api-gateway/src/main/resources/application.yml) uses Eureka to route requests. The [JWT filter](ecommerce-microservices/api-gateway/src/main/java/com/jadakeel/apigateway/security/JwtAuthFilter.java) passes the authenticated user ID and role to downstream services. After checkout, four Kafka topics carry the events that drive the choreography-based Saga.

| Topic | What happens | Where to look |
| --- | --- | --- |
| `order-events` | The order service saves a `CREATED` order and publishes its items, total and correlation ID. | [Order creation](ecommerce-microservices/order-service/src/main/java/com/jadakeel/order/service/impl/OrderServiceImpl.java) |
| `inventory-events` | A reservation starts payment processing. A reservation failure moves the order to `CANCELLED`. | [Order state changes](ecommerce-microservices/order-service/src/main/java/com/jadakeel/order/saga/OrderSagaHandler.java) |
| `payment-events` | A successful payment confirms the reservation. A failed payment cancels the reservation and the order moves to `FAILED`. | [Inventory handler](ecommerce-microservices/inventory-service/src/main/java/com/jadakeel/inventory/saga/InventorySagaHandler.java) |
| `shipping-events` | Successful shipment processing moves the order to `OUT_FOR_DELIVERY`. A failure triggers a refund attempt and marks the order `FAILED`. | [Payment handler](ecommerce-microservices/payment-service/src/main/java/com/jadakeel/payment/saga/PaymentSagaHandler.java) |

These compensating actions run asynchronously. An order ID confirms creation. Check the order, payment and shipping records separately to see how far processing has progressed.

## Architecture

The [Maven project](ecommerce-microservices/pom.xml) contains the nine services listed below and a shared library for event types, DTOs and utilities. The services use PostgreSQL for users, products, orders, payments and shipping, and MongoDB for inventory and notifications. The [Compose stack](ecommerce-microservices/docker-compose.yml) also includes Redis, Kafka and ZooKeeper.

## Run locally

Install the following tools before starting the services.

- Java 17+
- Maven 3.8+
- Docker and Docker Compose

```bash
git clone https://github.com/jadAkeel/smartOrder-microservecis.git
cd smartOrder-microservecis/ecommerce-microservices
mvn clean package -DskipTests
docker compose up --build -d
docker compose ps
```

The following addresses use the default Compose ports. Open a second terminal in the same directory for requests and logs.

- Eureka dashboard: `http://localhost:8761`
- API Gateway: `http://localhost:8080`
- Auth service: `http://localhost:8086`
- Order service: `http://localhost:8081`
- Product service: `http://localhost:8087`
- Inventory service: `http://localhost:8082`
- Payment service: `http://localhost:8083`
- Notification service: `http://localhost:8084`
- Shipping service: `http://localhost:8085`

## Try an order

Send requests to `http://localhost:8080`. Use test data and a local account.

1. Call `POST /api/auth/register` with `fullName`, `email` and a password of at least eight characters. Keep the returned `userId` and `token`. Use `POST /api/auth/login` for an existing account.
2. Include `Authorization: Bearer <token>` on subsequent requests. Create a product with `POST /api/products` using its name, category and a positive price. Save the returned `id`.
3. Create stock with `POST /api/inventory`. Set `productId` to the saved ID, supply a name and set `quantity` to at least one.
4. Send the example below to `POST /api/orders`. Replace the sample UUIDs with the user and product IDs from the previous steps. The [order controller](ecommerce-microservices/order-service/src/main/java/com/jadakeel/order/controller/OrderController.java) checks that `customerId` matches the authenticated user.

```json
{
  "customerId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "items": [
    {
      "productId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "productName": "Smartphone",
      "quantity": 1,
      "price": 799.99
    }
  ]
}
```

Save the returned `orderId` and follow the workflow with these requests.

| Request | What to inspect |
| --- | --- |
| `GET /api/orders/{orderId}` | Current order status and total |
| `GET /api/payments/order/{orderId}` | Payment record for the order |
| `GET /api/shipping/order/{orderId}` | Shipment details once created |
| `GET /api/notifications/order/{orderId}` | Notifications associated with this order |

For a failure case, submit a second order for more units than the available stock. Follow the reservation failure in the order service logs and check for a `CANCELLED` status.

```bash
docker compose logs -f order-service inventory-service payment-service shipping-service
```

## Testing

From `ecommerce-microservices`, run the Maven suite.

```bash
mvn test
```

The [order tests](ecommerce-microservices/order-service/src/test/java/com/jadakeel/order/service/OrderServiceImplTest.java) and [payment tests](ecommerce-microservices/payment-service/src/test/java/com/jadakeel/payment/service/PaymentServiceImplTest.java) cover service behavior. The local walkthrough above exercises the connections between services.

Stop the local stack from the same directory with `docker compose down`.

## Project Structure

```text
ecommerce-microservices/
  common-library/        Shared events, DTOs, and utilities
  service-registry/      Eureka service discovery
  api-gateway/           Spring Cloud Gateway and JWT filter
  auth-service/          Registration, login, JWT creation, users
  product-service/       Product catalog APIs
  order-service/         Order creation and order Saga coordination
  inventory-service/     Inventory items, reservation, Saga handling
  payment-service/       Payment processing and compensation
  notification-service/  Notification storage and event handling
  shipping-service/      Shipment creation and delivery assignment
  docker-compose.yml     Local distributed environment
```

## Author

Jad Akil

- GitHub: [jadAkeel](https://github.com/jadAkeel)
- Email: [jadakeel05@gmail.com](mailto:jadakeel05@gmail.com)
