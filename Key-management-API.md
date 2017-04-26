The Functions Runtime exposes a management API that enables consumers to programmatically add, delete, and update function keys.

Since this API is exposed by the runtime, the base URL is: `https://<functionappname>.azurewebsites.net/`

## **Function keys collection resource:** _admin/functions/{functionname}/keys_
### **GET**

_Retrieves the function keys_

Request:

```
GET /admin/functions/{functionname}/keys
```

Response:

``` json
{
  "keys": [
    {
      "name": "keyname",
      "value": "keyvalue",
      "links": [
        {
          "rel": "self",
          "href": "https://baseuri/admin/functions/{functionname}/keys/{keyname}"
        }
      ]
    }
  ],
  "links": [
    {
      "rel": "self",
      "href": "http://baseuri/admin/functions/{functionname}/keys"
    }
  ]
}
```
## **Function key resource:** _admin/functions/{functionname}/keys/{keyname}_
### **PUT**

_Creates or updates the key at the specified resource_

Request:

```
PUT /admin/functions/{functionname}/keys/{keyname}

{
  "name": "keyname",
  "value" : "keyvalue"
}
```

Response:

`HTTP Status: 200` or `201` if created

``` json
{
  "name" : "keyname",
  "value" : "keyvalue",
  "links": [
    {
      "rel": "self",
      "href": "https://baseuri/admin/functions/{functionname}/keys/{keyname}"
    }
  ]
}
```
### **POST**

_Creates or updates the key at the specified resource with an auto generated key_

Request:

```
POST /admin/functions/{functionname}/keys/{keyname}
```

Response:

`HTTP Status: 200` or `201` if created

``` json
{
  "name" : "keyname",
  "value" : "keyvalue",
  "links": [
    {
      "rel": "self",
      "href": "https://baseuri/admin/functions/{functionname}/keys/{keyname}"
    }
  ]
}
```
### **DELETE**

_Deletes the key identified by the URI_

Request:

```
DELETE /admin/functions/{functionname}/keys/{keyname}
```

Response:

`HTTP Status: 204`
## **Host keys collection resource:** _admin/host/keys_

The host keys collection resource exposes the same APIs as the function keys collection resource.

**Note**: The master  key is **not** returned on a GET request
## **Host key resource:** _admin/host/keys/{keyname}_

The host key resource exposes the same APIs as the function keys collection resource.

**Note**: The master  key is exposed under the reserved name **_master** and **DELETE** is not supported