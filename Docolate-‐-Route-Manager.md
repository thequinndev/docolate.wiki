# The Route Manager
> Not yet in npm
```
npm i @thequinndev/docolate
```
> Throughout this documentation the words, endpoint, route or operation can be used interchangeably. They all refer to a HTTP endpoint.

## Defining a Route
```typescript
// Import RouteManager from the route-manager module
import { RouteManager } from '@thequinndev/docolate/route-manager'
// Import zod for your schemas
import { z } from 'zod'

// Initialize the RouteManager
const routeManager = RouteManager()

// Define your first operation
const getUsers = routeManager.endpoint({
    operationId: 'getUsers',
    method: 'get',
    path: '/users',
    accepts: {
        query: z.object({
            userId: z.number()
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
```
### Route Components
* **operationId** - ``string`` - ``[required]`` - a unique ID that describes this endpoint's operation. 
    * This will also be used for targeting this endpoint when documenting or implementing it.
* **method** - ``string`` - ``[required]`` - http method - one of get/post/put/patch/delete
* **path** - ``string`` - ``[required]`` - the path for your endpoint - must contain a leading /
* **accepts** - ``object`` - ``[optional]`` - an object containing 3 keys: path, query, body - representing path parameters, query parameters and the request body.
    * **path** - ``ZodObject`` - ``[optional]`` - each key of the zod object represents a valid path variable
    * **query** - ``ZodObject`` - ``[optional]`` - each key of the zod object represents a valid query parameter
    * **body** - ``ZodObject`` - ``[optional]`` - represents the request body
* **returns** - ``Record<StatusCodes, ZodAny>`` - ``[required]`` - an object where each key is a response status code mapped to a zod schema (what the endpoint returns)
    * StatusCodes, e.g. 200, 400, 404

## Defining a Route Group
Groups are the next layer for the RouteManager. These allow you to group together endpoints by a common entity, for example: https:\/\/my-api.com\/v1``/users``. For the users namespace you want to declare this group of operations.
* getUser - ``GET`` - Get a single user
* getUsers - ``GET`` - Search users
* createUser - ``POST`` - Create a new user
* updateUser - ``PUT`` - Update an existing user
* deleteUser - ``DELETE`` - Delete an existing user

You simply provide an array of your created endpoints to the function ``endpointGroup``.
```typescript
const userGroup = routeManager.endpointGroup([
    getUser,
    getUsers,
    createUser,
    updateUser,
    deleteUser,
])
```
### Base Path
You can also optionally include a base path to all endpoints in the group.
```typescript
const userGroup = routeManager.endpointGroup([
    ...
    getUsers,
    ...
], '/users')
```
Then your endpoints no longer require their own namespace bases
```typescript
const getUsers = routeManager.endpoint({
    operationId: 'getUsers',
    method: 'get',
    // path: '/users',
    // becomes just ''
    path: '',
    ...
})
```