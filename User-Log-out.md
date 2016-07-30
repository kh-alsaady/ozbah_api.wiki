### EndPoint
```
DELETE http://52.32.142.241/api/v1/sessions
```
  Logout User

### Headers
| Name          | Description                     | Required/Optional  |
| ------------- | ------------------------------  | ------------------ |
| access_token  | user's access token             |  Required          |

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
###Error Response
[Other errors](https://github.com/kh-alsaady/ozbah_api/wiki/Errors)
