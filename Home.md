# Init JWT

To init your Json Web Token, you need to call `Init JWT` node
while initialize your JWT you can set the `SecretKey`

![image](https://github.com/P0mmeDeTerre/JWT/assets/63980206/5d658bcd-c74d-4836-b038-1ff45e3b96d9)

You can obtain a reference to the last initialized JWT by calling the `JWT` node. 

![image](https://github.com/P0mmeDeTerre/JWT/assets/63980206/57ffb87f-043e-4cef-a48c-713b36730e92)

---

# Generate JWT

To generate a Json Web Token, call the `Generate JWT` node

![image](https://github.com/P0mmeDeTerre/JWT/assets/63980206/d70059e2-c34d-40e0-9d84-e8ed64083259)


### Payload

Current time ('iat') and expiration time ('exp') are added by default when generating JWT

The node allows you to add your customs informations to the payload

### Header
'typ' and 'alg' are added by default when generating JWT

'typ' will always have the value 'JWT'

'alg' will have the selected hash algorithm

The node allows you to add your customs informations to the header


### Validity

Validity must be 1 or higher, if not the token won't be valid

### Hash Algorithm

List of algorithm availible

- 	`SHA3-256`
-	`SHA-256`
-	`SHA3-512`
-	`SHA-512`
-	`SHA-1`
-	`MD5`
-	`SHA3-224`
-	`SHA-224`
-	`SHA3-384`
-	`SHA-384`


### Encode Secret Key Base64

You can encode your secret key in Base64 if you want

## Verify Token

Verify if the token is valid

`Hash Algorithm` and `Encode Secret Key Base64` must be the same as the given token

![image](https://github.com/P0mmeDeTerre/JWT/assets/63980206/ffed32ab-01bd-4ceb-af09-6419d5108ed2)

## Is Token Expired

if the 'exp' (expiration time) is lower than the current time, the token is expired

![image](https://github.com/P0mmeDeTerre/JWT/assets/63980206/8515fbc5-758d-43dc-82af-9dcde6d9f644)

# Send Request (Async)

Call the `Send Request` (Async) node to send an HTTP/*HTTPS request to your API / Server

/!\ IF YOU WANT TO AVOID ANY 'LAG' WHILE SENDING THE REQUEST, YOU MUST CALL THE ASYNC VERSION OF THE FUNCTION 
/!\ HTTPS requests will only work if you disable the SSL verification. this will skip the SSL CERTIFICAT VERIFICATION.

![image](https://github.com/P0mmeDeTerre/JWT/assets/63980206/c2680139-5c93-4f9e-838b-80576877ee42)

## Request Type

- `GET`
- `POST`
- `PUT`
- `DELETE`
- `PATCH`
- `HEAD`
- `OPTIONS`µ

## Debug
Will only works if the project is launch in debug mode

Logs from Curl will be shown in the cosole
![image](https://github.com/P0mmeDeTerre/JWT/assets/63980206/8c860694-b891-4fc8-ad4f-71e875c0eb5f)


## Callback
The `Callback` pin must be link to a cutom event if you want to get the response from the server

### Response
The `FString` Response pin is the server's reponse
The `Int`Code pin is the `Curl` response code

#### Parse Curl Code To String
This node is usefull to translate the Curl Code into the error

for example the Curl Code 0 will return All fine. Proceed as usual.

![image](https://github.com/P0mmeDeTerre/JWT/assets/63980206/90334676-01c7-4011-9a43-d55d3ee80a6b)

### Parse JsonString To Value
Once you send your request, the response is in JSON format, which can be difficult to use.

You can Call the `Parse JsonString To Value` to get a value from a field

![image](https://github.com/P0mmeDeTerre/JWT/assets/63980206/196a6d03-d018-4418-8a1e-261be161178f)


Example : 
If your JSON is 

`{
  "data" : 
  [
    {"UserId" : 0, "UserName" : "Hello"},
    {"UserId" : 2, "UserName" : "World"}
  ]
} `

If you want to get all users, the `Fields` will be `[data]`

If you want to get the second user, the `Fields` will be `[data][1]`

If you want to get the first user name, the `Fields` will be `[data][0][UserName]`


If the last field is an array, each object will be in a separate element of the array.
For example, "user1" would be in array[0], "user2" in array[1], and so on.
