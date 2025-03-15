# A note on union objects and properties
zod schemas that result in ``oneOf`` and ``anyOf`` will probably receive limited support by the RouteManager module. Especially in the domain of the ``OpenAPI`` building. If anything efforts will probably be made to condense generic zod schemas into a more uniform shape. The properties ``oneOf`` and ``anyOf`` are arguably anti-patterns as they produce unclear data structures that both the API and consumer have to deal with. The point of using zod as the schema engine is to take advantage of its parsing ability and for inferring and declaring _known_ data shapes. When building your endpoints you should try to aim for a minimal schema structure that informs the consumer of the desired shape. Any more advanced or interesting schemas could be used in the API services themselves.

## Primitives
Take ``z.string().or(z.number())`` as an example. At the consuming end, would you ever really want a value that could be either a string or a number? If you want to provide a string value that becomes a number then use ``z.coerce.number()``. Or simply just leave it as a string.

## Objects
In the case of objects there are also these considerations.
### Multiple entities
If you have an endpoint that could accept multiple ``user`` entities. Rather than using a zod ``or``, you might consider instead having 2 distinct endpoints. One for ``customer`` and one for ``employee``
```typescript
const customer = z.object({
  customerId: z.number(),
  name: z.string(),
  ...
})

const employee = z.object({
  employeeId: z.number(),
  name: z.string(),
  ...
})

// This creates overhead and complexity
const UserEndpointSchema = customer.or(employee)

// This allows for a uniform response
const CustomerEndpointSchema = customer
const EmployeeEndpointSchema = employee
```
### Object OR Array
If you have an endpoint that returns a single object for 1 result and an array for multiple results. You may consider just returning an array in all cases. If you return object OR array, then the consumer will have to first check which datatype it is before they can proceed. If it's an array they'll immediately know how to proceed.
```typescript
const customer = z.object({
  customerId: z.number(),
  name: z.string(),
  ...
})

// This creates overhead
const CustomerEndpointSchema = customer.or(customer.array())

// This allows for a uniform response
const CustomerEndpointSchema = customer.array()
```

## Backwards compatibility
You may be using union types to allow for backwards compatibility for your API. This is probably a problem that's better solved by versioning. Alternatively you could leave the consumer-facing structure as it was and account for the old cases behind the scenes.
