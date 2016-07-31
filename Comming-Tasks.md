### EndPoint
```
GET http://52.32.142.241/api/v1/user/comming_tasks
```
Get User's Comming Tasks

### Headers
| Name          | Description                     | Required/Optional  |
| ------------- | ------------------------------  | ------------------ |
| access_token  | user's access token             |  Required          |

### Example Request
```shell
curl -X GET \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  http://52.32.142.241/api/v1/user/comming_tasks
```

### Success Response

Status code - 200

```shell
{
  "success": true,
  "message": "Data found.",
  "data": {
    "first_task": {
      "date": "Sunday 31-07-2016",
      "task_name": "Filling Water"
    },
    "next_tasks": [
      {
        "date": "Monday 01-08-2016",
        "task_name": "Filling Water"
      },
      {
        "date": "Tuesday 09-08-2016",
        "task_name": "Filling Water"
      }
    ]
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