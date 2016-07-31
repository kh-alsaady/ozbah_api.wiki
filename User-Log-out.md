### EndPoint
```
GET http://52.32.142.241/api/v1/profile
```
Get User's Profile

### Headers
| Name          | Description                     | Required/Optional  |
| ------------- | ------------------------------  | ------------------ |
| access_token  | user's access token             |  Required          |

### Example Request
```shell
curl -X GET \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  http://52.32.142.241/api/v1/profile
```

### Success Response

Status code - 200

```shell
{
  "success": true,
  "message": "Data found.",
  "data": {
    "id": 1,
    "full_name": "Khalid Nasser ALsaadi",
    "email": "k.alsaady@clickapps.co",
    "profile_image": ""
  }
}
```

Status Code - 401 (Unauthorized)

```shell
{
  "success": false,
  "message": "Token expired please login first.",
  "data": {}
}
```