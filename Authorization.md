# Authorize from API
## SignUp

SignUp is required for all new users. If the user is already registered, the SignIn method should be called instead.

To receive an SMS code to a mobile device for signing up or signing in, call the `/users/verify` request:
```
curl -X POST \
  https://api.monetha.io/mth/v1/users/verify \
  -H 'Accept-Encoding: gzip, deflate' \
  -H 'Content-Type: application/json' \
  -d '{
	"country_code_iso": "LT", 
	"country_code": "370",  
	"phone_number": "68086090",  
	"device_id": "DEVICE_ID",
	"device_os": "android"
}'
```
The response:
```json
{
    "is_registered": false,
    "verification_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE1NjUzMjkwMTgsImlhdCI6MTU2NTMyODQxOCwiaWQiOjE4NjM2NTUsImNvdW50cnlfY29kZSI6IjAwMDEiLCJjb3VudHJ5X2NvZGVfaXNvIjoiTFQiLCJkZXZpY2VfaWQiOiJhIiwiZGV2aWNlX29zIjoiYW5kcm9pZCIsInBob25lX251bWJlciI6IjYzNDQ1NDczNjI4MDk1In0.Xf9DonU7vKqXiz7W08wfU7wBxnCVC7tHWoYlZLgWSts"
}
```
Now provide the received `verification_token` for the `users/signup` request.

```
curl -X POST \
  https://api.monetha.io/mth/v1/users/signup \
  -H 'Accept-Encoding: gzip, deflate' \
  -H 'Content-Type: application/json' \
  -d '{
  "verification_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE1NjUzMjkwMTgsImlhdCI6MTU2NTMyODQxOCwiaWQiOjE4NjM2NTUsImNvdW50cnlfY29kZSI6IjAwMDEiLCJjb3VudHJ5X2NvZGVfaXNvIjoiTFQiLCJkZXZpY2VfaWQiOiJhIiwiZGV2aWNlX29zIjoiYW5kcm9pZCIsInBob25lX251bWJlciI6IjYzNDQ1NDczNjI4MDk1In0.Xf9DonU7vKqXiz7W08wfU7wBxnCVC7tHWoYlZLgWSts",
  "verification_code": "RECEIVED_SMS_CODE"
}'
```

The response:
```json
{
    "auth_token": "Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE1NjgwMDcwNTgsImlhdCI6MTU2NTMyODY1OCwibmJmIjoxNTY1MzI4NjU4LCJpZCI6MTExNzQ1NSwiZGV2X2lkIjoiYSJ9.v_OYeH4Uh6cGOAJFsk2w1BMi7PtMChVu15AtCk58SQA",
    "user": {
        "country_code_iso": "LT",
        "first_name": "",
        "action_pts": 0,
        "client_id": null,
        "country_code": "370",
        "device_id": null,
        "is_email_verified": false,
        "is_kyced": false,
        "merchant_id": null,
        "phone_number": "68086090",
        "rating_pts": 0,
        "signed_deals_count": 0,
        "user_id": "1889d6d5-dcfc-4ffd-ad04-99030dc13f25",
        "tokens": 0
    }
}
```
When the user is registered, the `auth_token` can be used in [Monetha Rest API](/monetha/platform/wiki/Rest-API).

## SignIn

If you are a returning user, call the `users/signin` request
```
curl -X POST \
  https://api.monetha.io/mth/v1/users/signin \
  -H 'Accept-Encoding: gzip, deflate' \
  -H 'Content-Type: application/json' \
  -d '{
  "verification_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE1NjUzMjkwMTgsImlhdCI6MTU2NTMyODQxOCwiaWQiOjE4NjM2NTUsImNvdW50cnlfY29kZSI6IjAwMDEiLCJjb3VudHJ5X2NvZGVfaXNvIjoiTFQiLCJkZXZpY2VfaWQiOiJhIiwiZGV2aWNlX29zIjoiYW5kcm9pZCIsInBob25lX251bWJlciI6IjYzNDQ1NDczNjI4MDk1In0.Xf9DonU7vKqXiz7W08wfU7wBxnCVC7tHWoYlZLgWSts",
  "verification_code": "RECEIVED_SMS_CODE"
}'
```

# Authorize from the app
* Login from the web app: [www.monetha.io/user/login](https://www.monetha.io/user/login)
* Login from the Android app: [Play Store](https://play.google.com/store/apps/details?id=com.monetha.app)
* Login from the iOS app: [the App Store](https://apps.apple.com/app/id1351311808)