# SmartHomeAPI Usage



### To GET data

**URL** https://smarthomeapi.herokuapp.com/data/get

This url returns either an object (in curly braces '{}') or an array of objects if category parameter is not supplied.

Parameters | Type | Notes
--- | --- | ---
 address | integer | required
 category | string (case insensitive) | **optional**


**Examples**

https://smarthomeapi.herokuapp.com/data/get?address=1&category=test

https://smarthomeapi.herokuapp.com/data/get?address=1

---

### To POST data

**URL** https://smarthomeapi.herokuapp.com/data/post

This url creates a new object or updates an existing object with matching address and category attributes. This object is updated with the value parameter.

Parameters | Type | Notes
--- | --- | ---
 address | integer | required
 category | string (case insensitive) | required
value | string | required

**Examples**

https://smarthomeapi.herokuapp.com/data/post?address=1&category=test&value=hey