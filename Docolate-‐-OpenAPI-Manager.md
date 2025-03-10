# The OpenAPI Manager
Refer to the [Route Manager Wiki Page](https://github.com/thequinndev/docolate/wiki/Docolate-%E2%80%90-Route-Manager#the-route-manager) for how the route groups work for this example.

## Defining the OpenAPI Manager
The OpenAPI Manager is intended to be used per route group so you can make modular OpenAPI documents. These modular documents can be merged together into a larger document as required.

```typescript
import { OpenAPIManager } from '@thequinndev/docolate/route-manager'

// Create a new manager instance for your route group.
const userApiManager = OpenAPIManager({
    version: '3.0'
})
```
* **version** - ``'3.0' | '3.1'`` - the base OpenAPI version. This is used to infer the shape of the API documentation.

## Defining Documentation
This module aims to completely abstract API documentation from the API implementation. This is why no metadata other than the zod schemas and the bare minimum declaration is provided for each endpoint.

The ``OpenAPIManager`` is where you can declare this documentation. So first we will need to create some routes and a route group for this example.

```typescript
const getUsers = routeManager.endpoint({
    operationId: 'getUsers',
    method: 'get',
    path: '/users',
    accepts: {
        query: z.object({
            name: z.string(),
            dateOfBirth: z.string().date(),
        })
    },
    returns: {
        200: z.object({
            id: z.number(),
            name: z.string(),
            dateOfBirth: z.string().date(),
        }).array()
    }
})

const getUser = routeManager.endpoint({
    operationId: 'getUser',
    method: 'get',
    path: '/users/{userId}',
    accepts: {
        path: z.object({
            userId: z.number()
        })
    },
    returns: {
        200: z.object({
            id: z.number(),
            name: z.string(),
            dateOfBirth: z.string().date(),
        })
    }
})
```

```typescript
// Include these endpoints into the group
...
const userGroup = routeManager.endpointGroup([
    getUsers,
    getUser
])

// Selecting version 3.0
const userApiManager = OpenAPIManager({
    version: '3.0'
})

// As you add the endpoint groups, you can also add metadata annotations
userApiManager
.addEndpointGroup(userGroup) // Pass in the endpoint group
.withAnnotation('getUsers', { // Select one of the operations by operationId to annotate (the ID will autocomplete for you)
    path: {
        description: ''
    }
})

// Pass in the endpoint group
userApiManager.addEndpointGroup(userGroup, {
  // Select each of the operations by operationId to annotate them (the ID will autocomplete for you)
  getUser: {
    path: {
      description: "Get a single user by their user ID",
    },
  },
  getUsers: {
    path: {
      description: "Get users by name and date of birth",
    },
  }
})
```
### Annotation Values
* **path** - ``object`` - ``[optional]`` - Refers to the additional annotation values for https://swagger.io/specification/#path-item-object
    * **description** - ``string`` - ``[required]`` - The path's description
    * **summary** - ``string`` - ``[optional]`` - The path's optional summary