# JWT Tokens

## Access Token

* Expire Time: 5min
* Payload:
  ```
  {
   username: String
   permissions: [String]
  }
  ```

## Refresh Token

* Expire Time: 7d
* Payload:
  ```
  {
   username: String
  }
  ```