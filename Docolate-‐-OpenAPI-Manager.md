# The OpenAPI Manager
Refer to the [Route Manager Wiki Page](https://github.com/thequinndev/docolate/wiki/Docolate-%E2%80%90-Route-Manager#the-route-manager) for how the route groups work for this example.

## Defining the OpenAPI Manager
The OpenAPI Manager is intended to be used per route group so you can make modular OpenAPI documents. These modular documents can be merged together into a larger document as required.

```typescript
// Create a new manager instance for your route group.
const userApiManager = OpenAPIManager({
    version: '3.0'
})
```