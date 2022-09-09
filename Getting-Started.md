## Get API token and API secret

To use the API, an API token and API secret are required.  
It is assumed that the account to be used has been verified.

1. Go to settings page
2. Select "For Developers" from the sidebar
3. Click Generate button

## Testing with curl

curl is a very easy way to try out the API.  
If you are command line phobic, there are useful tools such as [postman](https://www.postman.com/) and [insomnia](https://insomnia.rest/).

```bash
curl -X POST -H "Content-Type: application/json" -d '{"message" : "Posting with API"}' "https://mattar-li.vercel.app/api/statuses/update?api_token=XXXX&api_secret=XXXX"
```