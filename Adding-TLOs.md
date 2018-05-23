## Adding TLOs via Pycrits - Basic

The first step in adding a TLO (Top Level Object) to CRITs via Pycrits is correctly providing Pycrits with correctly-privileged API information (see [Providing Credentials to Pycrits](https://github.com/Dynetics/pycrits/wiki/Providing-Credentials-to-Pycrits)). Pycrits will not work without this. Credentials can either be provided at the beginning of program execution or stored in environment variables. For this example, lets assume they've been correctly stored in an environment variable.

Lets start by importing Pycrits for use with our program
```
import pycrits
```

Next, determine the TLO you'd like to add. A list of TLOs can be found on the CRITs wiki (https://github.com/crits/crits/wiki). For my example, I'm going to choose an Backdoor.

For each TLO, you'll also need to include two more import statements. One for the object itself and one for the vocabulary associated with the object. These import statements will follow the same naming convention regardless of TLO.
```
from pycrits.backdoor import Backdoor
from pycrits.vocabulary import CRITsBackdoor
```

Now, lets create our Backdoor and give it a name.
```
myBackdoor = Backdoor()
```

If you're noticing how similar this is to querying a TLO thus far, you'd be absolutely correct! The majority of calls to Pycrits will look very similar!

This time, the function we will be executing to add a single TLO is titled '.new'. To keep things concise, I selected a TLO (backdoor) that does not accept file uploads; This is something that will be discussed further in the advanced section. Just like .objects, .new accepts a dictionary this time tited "params" that dictate what fields we should add to our object. Also, like with a query, we will need to take a peek at the TLO's own file (backdoor.py) to see exactly which fields are required for our new TLO. Note that attempting to create a TLO without one of these required fields will result in an error thrown. Below I have included the relevant section of backdoor.py:
```
    # Fields that are REQUIRED to be provided by the user
    # when creating a new object of type Backdoor
    _default_fields = [
        bac.NAME,
        bac.SOURCE,
    ]
```
This snippet lets us know that, when creating a new backdoor in CRITs, we are REQUIRED to provide both a NAME and a SOURCE. It is important to read the comments in the source code around these sections as some of the TLOs have specific values that must be provided in specific cases but not in others. This specific snippet has no comments, so we can assume that creating a backdoor will always require a name and a source. Since this is a simple example, we will only be providing CRITs with the bare minimum to create a backdoor, but note that many other fields can be specified as needed.

Now that we know which fields we would like to include, we can create our params. In my case, I am creating a backdoor of name "foo" and of source "bar":
```
myParams = {
    CRITsBackdoor.NAME:"foo",
    CRITsBackdoor.SOURCE:"bar",
}
```
Now we're ready to create our object:
```
result = myBackdoor.new(params=myParams)
```

This means our total program looks something like:
```
import pycrits
from pycrits.backdoor import Backdoor
from pycrits.vocabulary import CRITsBackdoor

myBackdoor = Backdoor()
myParams = {
    CRITsBackdoor.NAME:"foo",
    CRITsBackdoor.SOURCE:"bar",
}
result = myBackdoor.new(params=myParams)
```
Note that, in this case, result will return a json object including a message and, if successful, the ID of the newly created TLO.

Congratulations!! You've just added your first TLO to CRITs via Pycrits! 

## Adding TLOs via Pycrits - Advanced

### "POST-Specific fields"
You'll notice when looking at the python file for some TLOs, you'll see a few terms defined as such (this particular excerpt is taken from actor.py):
```
#POST-Specific fields
a.IDENTIFIER_TYPE,
a.IDENTIFIER,
```
When a TLO has this message, it indicates that fields below the message can be used to put data into CRITs, but a field by that name cannot be used to retrieve data. For example, Actor.py has "IDENTIFIER" and "IDENTIFIERS". The difference is that IDENTIFIER is used during creation (POST) to attribute an identifier to an Actor, but stored in a list titled "IDENTIFIERS" due to the fact that multiple identifiers can be associated with one Actor. Therefore, during querying, "IDENTIFIERS" must be used to reference this field.


### File Uploads
Some TLOs (ex. PCAPs) require a file to be uploaded at creation, while others (ex. Raw) allow a file to be uploaded under certain circumstances. For circumstantial file uploads, typically a parameter "DATA_TYPE" is required to specify rather an actual file will be provided (path must be provided directly to .new()) or if metadata will be passed along with other parameters ("DATA"). For a quick example, lets upload a new "Raw" TLO. As we always should, lets first check the required fields of Raw.

Example:
```
    # If UPLOAD_TYPE is 'file', a file must be specified in the call to .new along with the requireds below
    # If UPLOAD_TYPE is 'metadata', data must be specified
    _default_fields = [
        raw.SOURCE,
        raw.UPLOAD_TYPE, #<--------- one of file or metadata
        raw.DATA_TYPE, #<--------- one of json or text
        raw.TITLE,
        # raw.DATA <------ only required if upload type is metadata
    ]
```

Since we are uploading a file, our UPLOAD_TYPE will be 'file'. This means that we are not required to utilize the "DATA" parameter, as we will be passing the path to our file. Now, our request:

```
raw = Raw()
params = {
    CRITsRaw.SOURCE:'mySource',
    CRITsRaw.UPLOAD_TYPE:'file',
    CRITsRaw.DATA_TYPE:'json',
    CRITsRaw.TITLE:'NewJson',
}
response = raw.new(params=params, file='/home/foo/bar/new.json')
```


### Error Handling
Since Pycrits currently doesn't provide much error handling on more complex functions, (ex. when files should be uploaded), its important to adhere to the standards listed in the comments of each TLO file. If Pycrits doesn't throw any errors, its still important to check what's actually returned (var "response" in this case) as the Authenticated API can return errors (in json format) that Pycrits may not be checking for. Don't assume that, because a request went through without error from Pycrits, data has actually been successfully uploaded to CRITs. Always check the response var for the message, an http code, etc. A detailed description of what this response var may contain can be found on the Authenticated API's documentation. (https://github.com/crits/crits/wiki/Authenticated-API#updating-tlos-through-the-api-using-patch)





