### EndPoint
```
DELETE http://52.32.142.241/api/v1/sessions
```
User's Logout

### Headers
| Name          | Description                     | Required/Optional  |
| ------------- | ------------------------------  | ------------------ |
| Authorization | user's access token             |  Required          |

### Example Request
```shell
curl -X DELETE \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  http://52.32.142.241/api/v1/sessions
```

### Success Response

Status code - 200

```shell
{
  "success": true,
  "message": "You logged out successfully",
  "data": {}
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