# General
In Papys, you can set the global configuration as follows:

```python

import papys.core as papys
from papys.config import PConfig

papys.set_config(PConfig())
```

# Settings
## log_level
Defines the log level, 1, 2 or 3, default is 2.
1. Info
2. Warning
3. Error

## post_convert_201
The reusability is a great thing. But sometimes it is tedious if you use the same logic for PUT and POST, for example. This is because a successful POST returns the http status code 201 created. A successful PUT 200 successful. You would now have to define in all action classes and action functions which code should be returned for "successful" and then make sure that subsequent actions are set to 201 for POST. This setting is available to rectify this situation. The default is True. If this setting is set to True, the behavior of Papys is as follows: If the http method = "POST" and the last status code = 200, then Papys automatically sends the http status code 201 back to the client. This means that you can also define all POST DAG for "Successful" with the code 200, analogous to GET and PUT. 

## return_error500_body
This setting determines whether a standardized error message is generated from error-code and message if the last status code = 500 and thus overrides the existing response body. The default is False.

## accept_default_lang
This setting determines which value should be set in Request.http_accept_language if this value is missing, i.e. if it has not been sent by the client or could not be identified by the WSGI server. The default is "en-US".

## Full configuration example

```python
import papys.core as papys
from papys.config import PConfig

my_config = PConfig(
    log_level=3,
    post_convert_201=False,
    return_error500_body=True,
    accept_default_lang="de-CH",
)

papys.set_config(my_config)
```
