Returns a single Mattar specified by the id parameter.

## URL

`https://mattar-li.vercel.app/api/statuses/show/:id`

## Example Request

```bash
curl https://mattar-li.vercel.app/api/statuses/show/cl7uaincm001009jna889c4x0
```

## Example Response

```json
{
  "id":"cl7uaincm001009jna889c4x0",
  "message":"テスト",
  "source":"Mattar Web Client",
  "userId":"wamosc",
  "isRemattar":false,
  "createdAt":"2022-09-09T09:42:53.878Z"
}
```