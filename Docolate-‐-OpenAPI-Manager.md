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

Now we get to the documentation. Below is the _bare minimum_ that will allow you to pass OpenAPI validation for the ``paths`` section of the spec file. This will be explained in more detail below, along with additional metadata you can include.

```typescript
// Pass in the endpoint group
userApiManager.addEndpointGroup(userGroup, {
    operations: {
        // Select each of the operations by operationId to annotate them (the ID will autocomplete for you)
        getUser: {
            // Provide operation metadata
            operation: {
                description: "Get a single user by their user ID",
            },
            // You can define metadata for your responses
            responses: {
                200: {
                    description: 'A successful response'
                }
            }
        },
        getUsers: {
            operation: {
                description: "Get users by name and date of birth",
            },
            // You can define metadata for your responses
            responses: {
                200: {
                    description: 'A successful response'
                }
            }
        },
        createUser: {
            operation: {
                description: "Create a new user",
            },
            // You can define metadata for your responses
            responses: {
                200: {
                    description: 'A successful response'
                }
            }
        }
    }
})
```
### OpenAPIManager.addEndpointGroup(endpointGroup, annotations?)
#### endpointGroup
The ``endpointGroup`` parameter is a list of endpoints created using the ``RouteManager.endpointGroup()`` function.
#### Annotation Values
The ``annotations`` parameter is where you can annotate the operations in your group. It is optional, however as you may know if you have dealt with OpenAPI, there is some **mandatory metadata**, so you _will_ need to specify this.
* **path** - ``object`` - ``[optional]`` - Refers to the additional annotation values for https://swagger.io/specification/#path-item-object
    * **description** - ``string`` - ``[optional]`` - The path's description
    * **summary** - ``string`` - ``[optional]`` - The path's optional summary
* **operations** - ``Record<OperationIds, object>`` - ``[optional]`` - A key value pair of your operation IDs to operation annotations
    * **operation** - ``object`` - ``[optional]`` - All metadata provided [here](https://swagger.io/specification/#operation-object) is included, **except for what's inferred from your endpoint groups**:
        * ``description``, ``summary``, ``deprecated``, ``security``, ``servers``, ``callbacks``, ``externalDocs`` <-- included
        * ``operationId``, ``parameters``, ``requestBody``, ``responses`` <-- excluded
            * ``requestBody`` and ``responses`` are annotated separately
    * **requestBody** - ``object`` - [optional] - All metadata provided [here](https://swagger.io/specification/#request-body-object)
        * ``example`` and ``examples`` are also included here and will become type safe. These examples will be added to the ``content`` object.
    * **responses** - ``Record<StatusCodes, object>`` - ``[optional]`` - A mapping of your operation's status codes to its response annotation
        * Includes all metadata mentioned [here](https://swagger.io/specification/#response-object) **except** for ``content`` which is inferred
            * ``example`` and ``examples`` are also included here and will become type safe. These examples will be added to the ``content``  


### Fuller Example
Here is a more complete annotation example, including ``deprecation``, ``examples``, ``requestBody`` and ``paths`` annotation
```typescript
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