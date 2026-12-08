---
description: Guides the creation of new API endpoints. Use when adding routes, handlers, or controllers to the project.
---

# API Endpoints

A new endpoint should be indistinguishable from the ones already in the project. Read one existing endpoint of the same kind first and match it. Where the project has no established pattern, the conventions below are the default.

Examples use TypeScript file names. In another language, keep the same structure and use that language's module naming (for example `order_items_controller.py`).

## Where files live

```
src/
  routes/
    index.ts                    # the only place routes are registered
    order-items.routes.ts       # path, method, middleware, handler reference; no logic
  controllers/
    order-items.controller.ts   # validate input, call the service, shape the response
  services/
    order-items.service.ts      # business logic; never touches request or response objects
  errors/
    app-error.ts                # AppError and the central error handler
```

- One routes file, one controller, and one service per resource. Add to a resource's existing files before creating new ones.
- A handler that needs logic from another resource calls that resource's service, never its controller.
- Tests sit beside the code they cover: `order-items.controller.test.ts`.

## Naming

| Thing | Convention | Example |
|---|---|---|
| URL path | plural noun, lowercase, kebab-case, versioned | `/api/v1/order-items` |
| Nested resource | at most one level deep | `/api/v1/orders/:orderId/items` |
| Path parameter | camelCase, named for the resource | `:orderId`, not `:id` |
| Query parameter | camelCase | `?sortBy=createdAt&limit=20` |
| File | resource name as it appears in the URL, plus its role | `order-items.routes.ts` |
| Handler | verb + resource | `listOrderItems`, `getOrderItem`, `createOrderItem`, `updateOrderItem`, `deleteOrderItem` |
| JSON field | camelCase | `createdAt` |
| Error code | SCREAMING_SNAKE_CASE, never renamed once published | `ORDER_ITEM_NOT_FOUND` |

The HTTP method carries the verb, so paths contain nouns only:

| Action | Method and path | Success status |
|---|---|---|
| List | `GET /order-items` | 200 |
| Fetch one | `GET /order-items/:orderItemId` | 200 |
| Create | `POST /order-items` | 201 |
| Partial update | `PATCH /order-items/:orderItemId` | 200 |
| Delete | `DELETE /order-items/:orderItemId` | 204, no body |

An action that does not map to one of these is a `POST` to a sub-path of the resource, such as `POST /orders/:orderId/cancel`. That is the only place a verb appears in a path.

## Error handling

Handlers throw; one central handler responds.

- Throw an `AppError` carrying the HTTP status, an error code, a message that is safe to show a client, and optional details:

  ```ts
  throw new AppError(404, "ORDER_ITEM_NOT_FOUND", "Order item not found.");
  ```

- Controllers and services never write an error response themselves, and never catch an error only to reformat it. Catch only when there is something to do about it: retry, fall back, or rethrow as a more specific `AppError`.
- Validate params, query, and body in the controller before calling the service. A validation failure is a 400 `VALIDATION_ERROR` with one `details` entry per invalid field.
- Anything that is not an `AppError` is a bug or an outage. The central handler logs it with the request ID and returns 500 `INTERNAL_ERROR` with a generic message. Stack traces, SQL, and upstream error text never reach the client.

| Status | Use for | Code |
|---|---|---|
| 400 | malformed or invalid input | `VALIDATION_ERROR` |
| 401 | missing or invalid credentials | `UNAUTHENTICATED` |
| 403 | authenticated but not allowed | `FORBIDDEN` |
| 404 | resource does not exist | `<RESOURCE>_NOT_FOUND` |
| 409 | request conflicts with current state | a code naming the conflict, such as `EMAIL_ALREADY_REGISTERED` |
| 500 | anything unexpected | `INTERNAL_ERROR` |

Clients branch on `code`, never on `message`, so the message can be reworded freely and the code cannot.

## Response shape

Every JSON response is an envelope with exactly one of `data` or `error` at the top level.

Single resource:

```json
{
  "data": { "id": "oi_123", "quantity": 2, "createdAt": "2026-01-15T09:30:00Z" }
}
```

List:

```json
{
  "data": [{ "id": "oi_123", "quantity": 2, "createdAt": "2026-01-15T09:30:00Z" }],
  "meta": { "limit": 20, "nextCursor": "b2lfMTIz" }
}
```

Error:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Request body is invalid.",
    "details": [{ "field": "quantity", "issue": "Must be greater than 0." }]
  }
}
```

- The top level is always an object: never a bare array, string, or boolean.
- List endpoints always paginate and always return `meta`. `nextCursor` is `null` on the last page.
- IDs are strings. Timestamps are ISO 8601 in UTC. Money is an integer in minor units plus a currency code.
- A field with no value is `null`, not absent, so every response for a resource has the same keys.
- Build the response from an explicit response type. Never return a database row as-is: it leaks internal fields such as password hashes and flags.

## Before committing

Every item must be true for each new or changed endpoint:

- [ ] The route is registered in `src/routes/index.ts` and reachable at its documented path.
- [ ] Params, query, and body each have a validation schema, and the handler reads only validated values.
- [ ] The route has auth middleware, or is marked public with a comment saying why.
- [ ] Tests exercise the endpoint through the HTTP layer: one success case, one validation failure, and one case for each other error the handler can throw.
- [ ] Every error path throws `AppError`; no handler builds an error response.
- [ ] Success responses use the envelope and the status from the table above.
- [ ] The API documentation (the OpenAPI spec, or the project's endpoint list) describes the endpoint, updated in the same commit.
- [ ] Lint, type-check, and the full test suite pass, and no debug logging or commented-out code remains.
