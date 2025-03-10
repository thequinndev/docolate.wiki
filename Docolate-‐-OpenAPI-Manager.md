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
First we set up the endpoint group
```typescript
// Include these endpoints into the group
const userGroup = routeManager.endpointGroup([
    getUsers,
    getUser
])
```

Then we set up the OpenAPIManager - for this example we will use version 3.0
```typescript

// Selecting version 3.0
const userApiManager = OpenAPIManager({
    version: '3.0'
})

```

```typescript
// Pass in the endpoint group
userApiManager.addEndpointGroup(userGroup, {
    paths: {
        '/users': {
            description: 'Top level user path'
        },
        '/users/{userId}': {
            description: 'Top level user by ID path'
        }
    },
    operations: {
        // Select each of the operations by operationId to annotate them (the ID will autocomplete for you)
        getUser: {
            // Provide operation metadata
            operation: {
                description: "Get a single user by their user ID",
                summary: "Get a single user",
                deprecated: true
            },
            // You can define metadata for your responses
            responses: {
                200: {
                    description: 'A successful response',
                    // You can define examples (these will be type safe)
                    examples: {
                        example1: {
                            id: 123,
                            name: 'John Smith',
                            dateOfBirth: '1987-02-14'
                        }
                    }
                }
            }
        },
        getUsers: {
            operation: {
                description: "Get users by name and date of birth",
                summary: "Search users"
            },
            // You can define metadata for your responses
            responses: {
                200: {
                    description: 'A successful response',
                    // You can define examples (these will be type safe)
                    examples: {
                        singleUser: [{
                            id: 123,
                            name: 'John Smith',
                            dateOfBirth: '1987-02-14'
                        }]
                    }
                }
            }
        },
        createUser: {
            operation: {
                description: "Create a new user",
                summary: "Create user"
            },
            // You can define the requestBody metadata here if it exists
            requestBody: {
                // You can define an example (this will be type safe)
                example: {
                    name: 'John Smith',
                    dateOfBirth: '1987-02-14'
                }
            },
            // You can define metadata for your responses
            responses: {
                200: {
                    description: 'A successful response',
                    // You can define examples (these will be type safe)
                    examples: {
                        example1: {
                            id: 123,
                            name: 'John Smith',
                            dateOfBirth: '1987-02-14'
                        }
                    }
                }
            }
        }
    }
})
```
### Annotation Values
* **path** - ``object`` - ``[optional]`` - Refers to the additional annotation values for https://swagger.io/specification/#path-item-object
    * **description** - ``string`` - ``[required]`` - The path's description
    * **summary** - ``string`` - ``[optional]`` - The path's optional summary