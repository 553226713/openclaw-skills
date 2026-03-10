# API Design Skill

Design REST and GraphQL APIs with best practices.

## When to Use

- Creating new API endpoints
- Designing API contracts
- Reviewing API implementations

## Guidelines

1. **Resource Modeling**
   - Use nouns for resources (e.g., `/users`, `/orders`)
   - Use plural forms
   - Use hierarchical URLs for relationships

2. **HTTP Methods**
   - GET - Retrieve resources
   - POST - Create new resources
   - PUT/PATCH - Update resources
   - DELETE - Remove resources

3. **Status Codes**
   - 200 - OK
   - 201 - Created
   - 400 - Bad Request
   - 401 - Unauthorized
   - 404 - Not Found
   - 500 - Server Error

4. **Versioning**
   - Use URL versioning: `/v1/users`
   - Or header versioning

## Example

```
POST /v1/users
{
  "name": "John Doe",
  "email": "john@example.com"
}

Response: 201 Created
{
  "id": "usr_123",
  "name": "John Doe",
  "email": "john@example.com",
  "created_at": "2026-03-10T10:00:00Z"
}
```
