## Querying TLOs via Pycrits - Basic

The first step in querying a TLO (Top Level Object) to CRITs via Pycrits is correctly providing Pycrits with correctly-privileged API information (see "Providing Credentials to Pycrits"). Pycrits will not work without this. Remember, credentials can either be provided at the beginning of program execution or stored in environment variables. For this example, lets assume they've been correctly stored in an environment variable.

Lets start by importing Pycrits for use with our program
```
import pycrits
```

Next, determine the TLO you'd like to add. A list of TLOs can be found on the CRITs wiki (https://github.com/crits/crits/wiki). For my example, I'm going to choose an Actor.

For each TLO, you'll also need to include two more import statements. One for the object itself and one for the vocabulary associated with the object. These import statements will follow the same naming convention regardless of TLO.
```
from pycrits.backdoor import Backdoor
from pycrits.vocabulary import CRITsBackdoor
```

Now, lets create our Backdoor and give it a name.
```
myBackdoor = Backdoor()
```

The function we will be executing to query a list of TLOs is titled '.objects()'. For simple usage of the objects function, we will just be specifying a query (there are more advanced features that will be discussed later). To decide how to form our query, lets look at the fields in either the vocab file (pycrits/vocabulary.py) or the TLO file (backdoor.py). Here is the relevant information stored in the Vocab file:
```
class CRITsBackdoor(CRITsCommon, CRITsPatchCommon):
    ALIASES = 'aliases'
    NAME = 'name'
    RELEASABILITY = 'releasability'
    SOURCE = 'source'
    VERSION = 'version'
    # Unique POST Parameters:
    DESCRIPTION = 'description'
    # Unique Patch Actions:
    # NONE

class CRITsCommon(object):

    '''
    Fields common to all TLOs
    '''
    ID = '_id'
    ACTIONS = 'actions'
    BUCKET_LIST = 'bucket_list'
    CAMPAIGN = 'campaign'
    CREATED = 'created'
    LOCATIONS = 'locations'
    MODIFIED = 'modified'
    OBJECTS = 'objects'
    RELATIONSHIPS = 'relationships'
    SCHEMA_VERSION = 'schema_version'
    SCREENSHOTS = 'screenshots'
    SECTORS = 'sectors'
    STATUS = 'status'
    TICKETS = 'tickets'
```
These two classes are relevant because the Backdoor class has fields that are specific to it, but also fields that are inherited from "CRITsCommon," a class that contains fields common to all TLOs. You can see that CRITsBackdoor also inherits from CRITsPatchCommon, however Patch information is not relevant to Querying and should be ignored for now.

Now that we know what fields we can query for, we can begin to form our query. Note that any fields not marked as either "Unique Post Parameters" or "Unique Patch Parameters" can be queried for. In my case, I would like CRITs to give me all backdoors that have a name "foo" and a version "1.0". Also note that if I didn't include a query parameter or provided Pycrits with an empty query, every backdoor that exists in CRITs would be returned to me.
```
myQuery = {
    CRITsBackdoor.NAME:"foo",
    CRITsBackdoor.VERSION:"1.0",
}
```

Now we can finally call .objects with our new query:
```
results = myBackdoor.objects(query=myQuery)
```

Making our code thus far look like:
```
import pycrits
from pycrits.backdoor import Backdoor
from pycrits.vocabulary import CRITsBackdoor

myBackdoor = Backdoor()
myQuery = {
    CRITsBackdoor.NAME:"foo",
    CRITsBackdoor.VERSION:"1.0",
}
results = myBackdoor.objects(query=myQuery)
```

So now we have all Backdoors with the name "foo" and version "1.0" in results, so lets iterate through and look at our corresponding IDs:
```
for temp in results:
    print temp.get(CRITsBackdoor.ID)

OUTPUT:
52g9ced19b25169adba7b6ea
```

And that's it! Hopefully this gave a better understanding of the basics of how to identify query-able fields in an object, create a query based on those fields, and ultimately retrieve data from CRITs.



## Querying TLOs via Pycrits - Advanced

This section will discuss topics not covered in the simple example above.

### Utilizing Mongo Operators for Querys
The class "MongoOperators" (vocabulary.py) can be utilized to modify queries with operators such as greater than, greater than/equal to, less than, less than/equal to, in, and not in. 
Example:
```
myQuery = {
    (CRITsBackdoor.VERSION + MongoOperators.LTE):'1.0',
}
```


### Specifying fields to return

The parameter "returnfields" is a list that the user can utilize to control which fields CRITs should populate. When querying for a TLO, CRITs will ALWAYS return the fields found in CRITsCommon (vocabulary.py), however the fields specific to each object can be filtered using "returnfields" (Note: this utilizes the "only" keyword referenced in the CRITs documentation)
Example:
```
returnfields = [CRITsBackdoor.NAME]
myBackdoor.objects(params=params, returnfields=returnfields)
```

### Using Regex
Including the param "useregex=True" will tell CRITs to treat all of your query expressions as Regex. There is currently no way to utilize Regex only on specific fields.

### Using __raw__
For those that prefer to specify their own parameters and bypass the majority of preparation that Pycrits does on the query, the __raw__ option is available. When passing your query as __raw__, note that the only preparation that Pycrits does is appending your API credentials. Data passed as __raw__ should be a dictionary and look exactly like a typical query would, only fully prepared for a web request to be made. 

### Request-related Parameters
Parameters "retries" (expecting integer), 'headers' (expecting dict), 'proxies' (expecting dict), and 'verify' (expecting bool) can all be manipulated in your call to .objects(). These fields are, by default, none/false. 

### Downloading Files
Pycrits does not currently support downloading files. This is a functionality that will be added in the near future.



