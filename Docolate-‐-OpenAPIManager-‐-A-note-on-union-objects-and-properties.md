# A note on union objects and properties
zod schemas that result in ``oneOf`` and ``anyOf`` will probably receive limited support by this library. If anything efforts will probably be made to condense generic zod schemas into a more uniform shape. The properties ``oneOf`` and ``anyOf`` are arguably anti-patterns as they produce non-uniform data structures that both the API and consumer have to deal with. The point of using zod as the schema engine is to take advantage of its parsing ability. 

## Primitives
Take ``z.string().or(z.number())`` as an example. At the consuming end, would you ever really want a value that could be either a string or a number? If you want to provide a string value that becomes a number then use ``z.coerce.number()``. Or simply just leave it as a string.