# Endpoints

## /login

* Method: POST
* Request Body:
```
{
 username: String
 password: String
}
```
* Response Body:
```
{
 access_token:  String
 refresh_token: String
}
```

## /logout

* Method: POST
* Request Headers:
  * Authorization: Bearer {refresh_token}

## /refresh

* Method: POST
* Request Headers:
  * Authorization: Bearer {refresh_token}
* Response Body:
```
{
 access_token:  String
}
```

## /verify

* Method: GET
* Request Headers:
  * Authorization: Bearer {auth_token}

