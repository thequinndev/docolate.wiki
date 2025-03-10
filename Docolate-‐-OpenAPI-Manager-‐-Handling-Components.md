# OpenAPI Manager - Handling Components
Part of an OpenAPI spec is the ``components``. This section will deal with ``components.schemas`` and perhaps also ``components.parameters``.

## The Component Factory
The only way currently in a zod schema to create a persistent anchor point inside the schema is to use the ``.describe()`` function. However as this is just a loose string definition it's more difficult to make it type safe. It's also something that should be abstracted. This is the purpose of the ``ComponentFactory``.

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

```
### Important note on arrays
This library doesn't currently support arrays AS components. However, arrays OF components are OK.
```typescript
// Instead of:
const entityArray = componentFactory.makeSchema(z.object(...).array(), 'Entity')

// Use:
const entityArray = componentFactory.makeSchema(z.object(...), 'Entity').array()
```

