### EndPoint
```
POST http://52.32.142.241/api/v1/sessions
```
  Login User


### Parameters
| Name                    | Description                                                | Required/Optional  |
| ----------------------- |:----------------------------------------------------------:|:------------------:|
| login                   | User's username or password                                |  Required          |
| password                | User's password                                            |  Required          |


### Example Request
```shell
curl -X POST \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json' \
  http://52.32.142.241/api/v1/sessions
```

### Success Response

Status code - 200

```shell
{
  "success": true,
  "message": "You logged in successfully",
  "data": {
    "id": 1,
    "full_name": "Khalid Nasser ALsaadi",
    "email": "k.alsaady@clickapps.co",
    "access_token": "bpSE2pMX4nAc2reWpmckL80gryF7M5yn/u1uGtBLZRo=",
    "profile_image": ""
  }
}
```
###Error Response

Status Code - 400

```
{
  "success": false,
  "message": "username/email and password are incorrect",
  "data": {}
}
```

Status Code - 400 (Bad Request)

```shell
{
  "success": false,
  "message": "Missing parameters param1, param2, ...etc",
  "data": {}
}
```