# OpenAPI Manager - Handling Components
Part of an OpenAPI spec is the ``components``. This section will deal with ``components.schemas`` and perhaps also ``components.parameters``.

## The Component Factory
The only way currently in a zod schema to create a persistent anchor point inside the schema is to use the ``.describe()`` function. However as this is just a loose string definition it's more difficult to make it type safe. It's also something that should be abstracted. This is the purpose of the ``ComponentFactory``.

## Schemas
```typescript
import { ComponentFactory } from '@thequinndev/docolate/route-manager'

const componentFactory = ComponentFactory({
    schemas: [
        // Think of each of these like #/components/schemas/{Item}
        'Error',
        'ApiDocumentation',
        'User'
    ]
})

const errorSchema = componentFactory.makeSchema(z.object({
    code: z.string(),
    message: z.string(),
}), 'Error')

const apiDocumentationSchema = componentFactory.makeSchema(z.object({
    apiVersion: z.string(),
    apiStatus: z.enum(['active', 'deprecated', 'inactive']),
    apiDocumentation: z.string().url(),
}), 'ApiDocumentation')

const userSchema = componentFactory.makeSchema(z.object({
    id: z.number(),
    name: z.string(),
    description: z.string(),
}), 'User')

const updateUser = routeManager.endpoint({
    operationId: 'updateUser',
    path: '/users/{userId}',
    method: 'put',
    accepts: {
        path: z.object({
            userId: userSchema.shape.id
        }),
        body: userSchema // Used here <<<<----------
    },
    returns: {
        200: userSchema, // Used here <<<<----------
        400: errorSchema.array(), // Used here <<<<----------
        404: errorSchema.array(), // Used here <<<<----------
        500: error500
    }
})

```
### A note on union objects and properties
https://github.com/thequinndev/docolate/wiki/Docolate-%E2%80%90-OpenAPIManager-%E2%80%90-A-note-on-union-objects-and-properties

### Important note on arrays
This library doesn't support arrays AS component schemas. However, arrays OF component schemas are OK.
```typescript
// Instead of:
const entityArray = componentFactory.makeSchema(z.object(...).array(), 'Entity')

// Use:
const entityArray = componentFactory.makeSchema(z.object(...), 'Entity').array()
```

## Parameters
> Read the comment about naming conventions, it's very important
```typescript
const componentFactory = ComponentFactory({
    schemas: [
        ...
    ],
    // You can also define some top-level parameters
    // Important: it's a very good idea to include 'query' or 'path' in the name to denote its purpose
    // This will help with auto-complete, but more importantly you don't want to get conflicts in your spec
    // Query parameters are generally optional, whereas path is generally required.
    // If you derive both off one zod schema you will be disappointed in one way or another
    parameters: [
        // Think of each of these like #/components/parameters/{Item}
        'PathUserId',
        'QueryUserName'
    ]
})
// Required
const userIdParameter = componentFactory.makeParameterItem(z.number(), 'PathUserId')

// Optional
const nameParameter = componentFactory.makeParameterItem(z.string().optional(), 'QueryUserName')


const getUserById = routeManager.endpoint({
    operationId: 'getUserById',
    path: '/users/{userId}',
    method: 'get',
    accepts: {
        path: z.object({
            userId: userIdParameter// Used here <<<<----------
        })
    },
    returns: {
        200: userSchema,
        400: errorSchema.array(),
        404: errorSchema.array(),
        500: error500
    }
})

const searchUsers = routeManager.endpoint({
    operationId: 'searchUsers',
    path: '/users',
    method: 'get',
    accepts: {
        query: z.object({
            name: nameParameter,// Used here <<<<----------
            description: userSchema.shape.description
        }).partial(),
    },
    returns: {
        200: userSchema.array(),
        400: errorSchema.array(),
        404: errorSchema.array(),
        500: error500
    }
})


```
