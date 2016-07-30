### EndPoint

```
POST http://52.32.142.241/api/v1/sessions
```

Login User 

### Parameters
| Name          | Description                     | Required/Optional  |
| ------------- | ------------------------------  | ------------------ |
| login         | User's username or email        |  Required          |
| password      | User's password                 |  Required          |

### Example Request
```shell
curl -X POST \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  http://52.32.142.241/api/v1/sessions
```

### Success Response

Status Code - 200

```shell
{
  "success": true,
  "message": "You logged in successfully",
  "data": {
    "id": 1,
    "full_name": "Khalid Nasser ALsaadi",
    "email": "k.alsaady@clickapps.co",
    "access_token": "ixmq15Pt9u60NHFDLiT1MibsMq6beRtXgdRBZuMQ3Q4=",
    "profile_image": ""
  }
}
```

Status Code - 400 (Bad Request)

```
{
  "success": false,
  "message": "username/email and password are incorrect",
  "data": {}
}
```

```shell
{
  "success": false,
  "message": "Missing Parameter parameter name"
}
```
