### EndPoint
```
GET http://52.32.142.241/api/v1/user/comming_tasks
```
Get User's Comming Tasks

### Headers
| Name          | Description                     | Required/Optional  |
| ------------- | ------------------------------  | ------------------ |
| Authorization | user's access token             |  Required          |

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
    "today_task": "No tasks today, Enjoy your day!",
    "next_tasks": [
      {
        "task_name": "Cooking",
        "date": "Wednesday 03-08-2016"
      },
      {
        "task_name": "Washing Kitchen",
        "date": "Thursday 04-08-2016"
      },
      {
        "task_name": "Filling Water",
        "date": "Friday 05-08-2016"
      },
      {
        "task_name": "Washing Living room (Alsalah) ",
        "date": "Friday 05-08-2016"
      }
    ]
  }
}

{
  "success": true,
  "message": "Data not found",
  "data": null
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