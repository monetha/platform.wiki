## SignUp

Request:
```
curl -X POST \
  https://api.monetha.io/mth/v1/users/verify \
  -H 'Accept-Encoding: gzip, deflate' \
  -H 'Content-Type: application/json' \
  -d '{
	"country_code_iso": "LT", 
	"country_code": "370",  
	"phone_number": "PHONE_NUMBER",  
	"device_id": "DEVICE_ID",
	"device_os": "android"
}'
```
Response:
```json
{
    "is_registered": false,
    "verification_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE1NjUzMjkwMTgsImlhdCI6MTU2NTMyODQxOCwiaWQiOjE4NjM2NTUsImNvdW50cnlfY29kZSI6IjAwMDEiLCJjb3VudHJ5X2NvZGVfaXNvIjoiTFQiLCJkZXZpY2VfaWQiOiJhIiwiZGV2aWNlX29zIjoiYW5kcm9pZCIsInBob25lX251bWJlciI6IjYzNDQ1NDczNjI4MDk1In0.Xf9DonU7vKqXiz7W08wfU7wBxnCVC7tHWoYlZLgWSts"
}
```

Request:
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

Response:

```json
{
    "auth_token": "Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE1NjgwMDcwNTgsImlhdCI6MTU2NTMyODY1OCwibmJmIjoxNTY1MzI4NjU4LCJpZCI6MTExNzQ1NSwiZGV2X2lkIjoiYSJ9.v_OYeH4Uh6cGOAJFsk2w1BMi7PtMChVu15AtCk58SQA",
    "user": {
        "country_code_iso": "LT",
        "first_name": "",
        "action_pts": 0,
        "client_id": null,
        "country_code": "0001",
        "device_id": null,
        "is_email_verified": false,
        "is_kyced": false,
        "merchant_id": null,
        "phone_number": "63445473628095",
        "rating_pts": 0,
        "signed_deals_count": 0,
        "user_id": "1889d6d5-dcfc-4ffd-ad04-99030dc13f25",
        "tokens": 0
    }
}
```

## SignIn