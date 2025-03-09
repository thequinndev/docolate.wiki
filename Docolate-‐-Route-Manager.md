# The Route Manager
> Not yet in npm
```
npm i @thequinndev/docolate
```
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
        })
    }
})
```

