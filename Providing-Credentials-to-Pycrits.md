Before any interaction with the CRITs Authenticated API can be done, the user MUST first provide pycrits with the URL to their CRITs instance, an API key, and the username associated with the API key. 

Pycrits supports four different methods to provide these credentials:
1. Providing them directly in your source code
2. Using the value of one environment variable: 'CRITS_ACCESS_TOKEN' formatted as 'url|username|api_key'
3. Using the value of three environment variables: 'CRITS_API_URL', 'CRITS_USER_ID', and 'CRITS_API_KEY'
4. Using the first line of a file formatted as 'url|username|api_key'

Method One:
```
# Note that these details must be specified at runtime
# and are NOT stored on disk by us
import pycrits
from pycrits.access_token import *
access_token(crits_url="http://crits.server/", user_id="foo", api_key='bar')
```

Example for methods two and three (no function calls required for Pycrits; Loaded automatically):
https://askubuntu.com/questions/58814/how-do-i-add-environment-variables/935295



Method Four:
```
# Again, these details must be specified at runtime
# and are NOT stored on disk by us
import pycrits
from pycrits.access_token import *
access_token(token_file="/path/to/token.file")
```

All further examples assume that you have correctly provided Pycrits with the aforementioned information and that a connection can be established between your machine and the CRITs server. It is also important to ensure that the CRITs user that Pycrits is running as has the desired permissions to modify the items that you instruct it to. 




