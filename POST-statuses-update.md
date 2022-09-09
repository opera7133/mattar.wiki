Create a new post for the user.

## URL

`https://mattar-li.vercel.app/api/statuses/update`

## Request Example

```bash
curl -X POST -H "Content-Type: application/json" -d '{"message":"New Mattar!", "source":"Mattar API"}' https://mattar-li.vercel.app/api/statuses/update
```

## Response Example

```json
{
  "id":"cl7uaincm001009jna889c4x0",
  "message":"New Mattar!",
  "source":"Mattar API",
  "ip":"x.x.x.x",
  "userId":"wamosc",
  "isRemattar":false,
  "createdAt":"2022-09-09T09:42:53.878Z"
}
```