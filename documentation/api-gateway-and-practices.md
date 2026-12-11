# API Gateway and Microservices Best Practices

## What is an API Gateway?

An API Gateway provides a single entry point for clients to communicate with different microservices.

### Functions of API Gateway
1. Provides one entry point for clients.
2. Routes requests to the appropriate service.
3. Supports authentication.
4. Supports rate limiting.
5. Helps manage communication between services.

### Example
When a customer places an order, the API Gateway routes the request to the Order Service.

## Five Microservices Best Practices

1. **Single Responsibility:** Each service should perform one specific business function.
2. **Loose Coupling:** Services should be independent of one another.
3. **Independent Deployment:** Each service should be deployable separately.
4. **Fault Isolation:** Failure in one service should not affect the entire application.
5. **Independent Scaling:** Services should be scaled based on their requirements.
