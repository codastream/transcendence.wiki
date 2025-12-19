**Presentation**: Zod is a TypeScript-first schema declaration and validation library.

Key advantages of using Zod in the project are:
- **Type Safety:** Eliminates the need to duplicate type definitions. You declare a validator once and Zod infers the static TypeScript type.
- **Runtime Validation:** Ensures that data coming from the frontend (API body, query params) or external sources matches the expected format before processing.
- **Developer Experience:** Concise chainable interface and excellent autocomplete support.

---

## Installation and configuration

```bash
npm install zod
```

No specific configuration file is required. Zod is imported directly into the files where validation is needed.

# Use cases

## Schema definition

```ts
import { z } from "zod";

// Validation logic
export const UserProfileSchema = z.object({
  id: z.number(),
  username: z.string().min(3).max(20),
  email: z.string().email(),
});

// Export type
export type UserProfile = z.infer<typeof UserProfileSchema>;
```

> [!NOTE]
> Conversion can be attempted with `z.cocerce.string()` (or any other type)

> [!TIP]
> Use `.strict()` on object schemas if you want to forbid unknown keys in the request body.


Primitive types are

- `z.string()`
- `z.number()`
- `z.boolean()`
- `z.symbol()`
- `z.undefined()`
- `z.null()`
...

## Validating API input in controller

```ts
import { UserProfileSchema } from './dtos/user.dto';

export const updateUserProfile = (req: FastifyRequest, res: FastifyResponse) => {

  const result = UserProfileSchema.safeParse(req.body);

  if (!result.success) {
    // result.error.format() returns a formatted error object
    return res.status(400).json({ 
      error: "Validation failed",
      details: result.error.format() 
    });
  }
};
```

## Generating DTOs

With [Fastify type providers](https://github.com/turkerdev/fastify-type-provider-zod) 

```bash
npm install fastify-type-provider-zod
```

```ts
// index.ts
import { 
  serializerCompiler, 
  validatorCompiler, 
  ZodTypeProvider 
} from 'fastify-type-provider-zod';

fastify.setValidatorCompiler(validatorCompiler);
fastify.setSerializerCompiler(serializerCompiler);

const app = fastify.withTypeProvider<ZodTypeProvider>();
```

Example of schema

```ts
// schemas/friends.schema.ts
import { z } from 'zod';

// Validation Schema for input = classic Zod usage
export const addFriendInputSchema = z.object({
  targetId: z.number({
    required_error: "L'ID de l'ami est requis",
    invalid_type_error: "L'ID doit être un nombre",
  }).int().positive(),
});

// Validation Schema for output = DTO
export const addFriendResponseSchema = z.object({
  relationId: z.number(),
});
```

> [!NOTE]
> By convention we could suffix with `InputSchema` for controller input validation objects and `ResponseSchema` for controller output validation


usage in routes

```ts
// route.ts`
app.post(
  '/users/friends',
  {
    schema: {
      body: addFriendInputSchema,
      response: {
        201: addFriendResponseSchema,
      },
    },
    addFriendHandler,
  },
);
```

## Using Zod for DTO of OpenAPI doc

```ts
// index.ts
// Register Swagger before routes
app.register(fastifySwagger, {
  openapi: {
    info: {
      title: 'Transcendence API',
      version: '1.0.0',
    },
  },
  transform: jsonSchemaTransform,
});

app.register(fastifySwaggerUi, {
  routePrefix: '/docs',
});
```

## Using Zod in the frontend

# Do's & Don'ts

| ✅ Do | ❌ Don't |
| :--- | :--- |
| Use `z.infer<typeof Schema>` to generate Types. | Write the TypeScript `interface` manually and separately from the validator. |
| Use `safeParse` to handle validation errors gracefully. | Use `.parse()` on user input (it throws an error and crashes if not caught). |
| Use `z.coerce` for query parameters (e.g., `?page=1`). | Manually parse strings to numbers before validation. |
| Centralize schemas in a `dto` or `types` folder. | Define schemas inside the controller function scope repeatedly. |

# Resources

| Type | Resource | Notes |
| :---: | :--- | :--- |
| 📄 | [Official Documentation](https://zod.dev/) | Comprehensive API reference |
| 🎥 | [Zod in 30 minutes](https://www.youtube.com/watch?v=L6BE-U3oy80) | Quick crash course |
| 💻 | [Zod Playground](https://zod-playground.vercel.app/) | Test schemas in the browser |
| 📦 | [zod-validation-error](https://www.npmjs.com/package/zod-validation-error) | Helper to format error messages nicely |
| 📦 | [fastift-type-provider-zod](https://github.com/turkerdev/fastify-type-provider-zod) | Bridge between Zod schemas and DTOs |

Legend: 📄 Doc, 📘 Book, 🎥 Video, 💻 GitHub, 📦 Package, 💡 Blog
