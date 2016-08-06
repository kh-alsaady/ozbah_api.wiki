### EndPoint
```
GET http://52.32.142.241/api/v1/archive/search
```
Search tasks in specified date

### Headers
| Name          | Description                     | Required/Optional  |
| ------------- | ------------------------------  | ------------------ |
| Authorization | user's access token             |  Required          |


### Parameters
| Name          | Description                     | Required/Optional  |
| ------------- | ------------------------------  | ------------------ |
| date          | date to get all tasks in        |  Required          |


### Example Request
```shell
curl -X GET \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
GET http://52.32.142.241/api/v1/archive/search
```

### Success Response

Status code - 200

```shell
{
  "success": true,
  "message": "Data found.",
  "data": [
    {
      "date": "Monday 01-08-2016",
      "user": "Khalid Nasser ALsaadi",
      "task": "Filling Water"
    },
    {
      "date": "Monday 01-08-2016",
      "user": "Ali Bamohammad",
      "task": "Washing Living room (Alsalah) "
    },
    {
      "date": "Monday 01-08-2016",
      "user": "Othman Albakry",
      "task": "Cooking"
    }
  ]
```
```shell
{
  "success": true,
  "message": "Data not found",
  "data": {}
}
```

### Errors Response

Status Code - 400

```shell
{
  "success": false,
  "message": "invalid date",
  "data": {}
}
```

[Other errors](https://github.com/kh-alsaady/ozbah_api/wiki/Errors)