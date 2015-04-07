Welcome to the SmartHomeAPI wiki!


# Usage



### To GET data

**URL** https://smarthomeapi.herokuapp.com/data/get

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

Parameters | Type | Notes
--- | --- | ---
 address | integer | required
 category | string (case insensitive) | required
value | string | required

**Examples**

https://smarthomeapi.herokuapp.com/data/post?address=1&category=test&value=hey