# AUTHENTICATION

To authenticate, call the /oauth/token passing \<clientid\>, \<username\>, \<password\>. This will return an <accessToken\> valid for 1h. You may then use this \<accessToken\> in your API calls.


### OPERATION = GET
### ENDPOINT
- production endpoint = http://app.bic-boxtech.org/oauth/token
- sandbox endpoint = http://test-bic-container.herokuapp.com/oauth/token

### HEADERS =
```
Content-Type = application/x-www-form-urlencoded
Authorization = Basic <clientid>
```
Note : there is a blank space between "Basic" and the \<clientid\>

### **Clientid**

You can use the TCD REST API in Production, on real data, or in a Sandbox, on test data.
- for production, *clientid* = YmljYXBwOmJpY3NlY3JldGFwcA==
- for sandbox, *clientid* = yyy

### BODY =
```
grant_type = password
username = <username>
password = <password>
```

### RESPONSE = JSON
Parse the "accessToken" in the JSON response :

```
{
  "accessToken": "3050740d58f5671071292657decf2f6656074a11",
  "accessTokenExpiresAt": "2016-07-13T10:17:42.231Z",
  "refreshToken": "f8c736c347715e63cd8f49f1e0c67ef9e94ec604",
  "refreshTokenExpiresAt": "2016-07-27T09:17:42.231Z",
  "client": {
    "id": "1",
    "client_id": "bicapp",
    "client_secret": "bicsecretapp",
    "grants": [
      "password"
    ],
    "redirectUris": [
      null
    ]
  },
  "user": {
    "id": "2",
    "username": "johndoe@yourcompany.com",
    "valid_email": true
  },
  "access_token": "3050740d58f5671071292657decf2f6656074a11"
}
```