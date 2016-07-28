# TARE_KG, TARE_LBS

These 2 services are passed a container number and return the container tare weight in kg (or lbs).

### OPERATION = GET
### ENDPOINT
- production endpoint = http://app.bic-boxtech.org/api/tare_kg/\<container_number\>
- production endpoint = http://app.bic-boxtech.org/api/tare_lbs/\<container_number\>
- sandbox endpoint = http://test-bic-container.herokuapp.com/api/tare_kg/\<container_number\>
- sandbox endpoint = http://test-bic-container.herokuapp.com/api/tare_lbs/\<container_number\>

### \<Container_number\>

For Sandbox, you may test you tare request with the following container number : GLDU5334260
Generally speaking, the container number format is AAAU9999999 :
- BIC Code of 4 characters
- Container number with 6 digits plus 1 check digit.

### HEADERS =
```
Authorization : Bearer <accessToken>
```
Note : there is a blank space between "Bearer" and the **accessToken**


### RESPONSE =
Tare weight is retruned as a decimal value, in kg or lbs depending on endpoint called.
The decimal separator is a '.' 
```
<tare_weight>
```
For example :
```
1234.56
```
If there is no container with this container number in the TCD, the returned value is empty; for example :
```
 
```

