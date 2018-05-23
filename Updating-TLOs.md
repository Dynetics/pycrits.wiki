## Updating TLOs

Updating TLOs can be one of the more confusing sections of Pycrits. It is recommended that anyone attempting to utilize Pycrits to update TLOs have a good understanding of the various fields found in CRITs. 

The first step in updating a TLO (Top Level Object) to CRITs via Pycrits is correctly providing Pycrits with correctly-privileged API information (see "Providing Credentials to Pycrits"). Pycrits will not work without this. Remember, credentials can either be provided at the beginning of program execution or stored in environment variables. For this example, lets assume they've been correctly stored in an environment variable.

For this example, we will be updating a Backdoor TLO. With that in mind, we will need to import the following:
```
from pycrits.backdoor import Backdoor
from pycrits.vocabulary import CRITsBackdoor
```

Then we define our backdoor as usual:
```
myBackdoor = Backdoor()
```
We also must know the ID of the object that we will be updating; For this example, the ID of the backdoor will just be 'abc123'

Now, we need to reference the relevant data located in vocabulary.py:
```
class CRITsBackdoor(CRITsCommon, CRITsPatchCommon):
    ALIASES = 'aliases'
    NAME = 'name'
    RELEASABILITY = 'releasability'
    SOURCE = 'source'
    VERSION = 'version'
    DESCRIPTION = 'description'
    # Unique POST Parameters:
    # NONE
    # Unique Patch Actions:
    # NONE

class CRITsPatchCommon(object):
    '''
    PATCH fields common to all TLOs
    '''
    ACTION_ADD = 'action_add'
    ACTION_UPDATE = 'action_update'
    ACTION_REMOVE = 'action_remove'
    ADD_OBJECT = 'add_object'
    ADD_RELEASABILITY = 'add_releasability'
    DESCRIPTION_UPDATE = 'description_update'
    FORGE_RELATIONSHIP = 'forge_relationship'
    RUN_SERVICE = 'run_service'
    SOURCE_ADD_UPDATE = 'source_add_update'
    SOURCE_REMOVE = 'source_remove'
    STATUS_UPDATE = 'status_update'
    TICKET_ADD = 'ticket_add'
    TICKET_UPDATE = 'ticket_update'
    TICKET_REMOVE = 'ticket_remove'
```
Notice that we selected CRITsBackdoor because we are editing a backdoor TLO and CRITsPatchCommon because it is an inherited class that is relevant to us (PATCH). Since backdoors contain no "Unique Patch Actions," our entire list of actions that we can perform on backdoor can be found in CRITsPatchCommon. For this example, we will select the action "TICKET_ADD".

This is where things can get tricky for a new user. There is no official documentation for each action, meaning the user must currently navigate to the CRITs source code found in crits/core/handlers.py (https://github.com/crits/crits/blob/master/crits/core/handlers.py) and manually inspect the parameters that CRITs is expecting to be provided with. In the case of ticket_add, the function looks something like this:
```
def ticket_add(type_, id_, ticket, user, **kwargs):
    :param ticket: The ticket to add.
    :type ticket: dict with keys "date", and "ticket_number".
    :param user: The user creating the ticket.
    :type user: str
    :returns: dict with keys:
            "success" (boolean),
            "object" (str) if successful,
            "message" (str) if failed.
```
The params type_, id_, and user are automatically passed by CRITs, so in this case we just need to worry about the param "ticket" defined as a "dict with keys data and ticket_number". With this in mind, we can build our params:
```
import datetime
# date must be in the format %Y-%m-%d %H:%M:%S.%f
formatted_date = datetime.datetime.now().strftime('%Y-%m-%d %H:%M:%S.%f')

data = {
    'action' : 'ticket_add',
    'ticket' : {
        'ticket_number' : '11',
        'date': formatted_date
    }
}
```
Pycrits will handle all other data that CRITs needs, this is the only information that must be passed. So now we can submit our patch request using the .update() feature:

```
response = myBackdoor.update(id='abc123', data=data)
```

Meaning our entire program looks like:
```
from pycrits.backdoor import Backdoor
from pycrits.vocabulary import CRITsBackdoor

myBackdoor = Backdoor()

import datetime
# date must be in the format %Y-%m-%d %H:%M:%S.%f
formatted_date = datetime.datetime.now().strftime('%Y-%m-%d %H:%M:%S.%f')

data = {
    'action' : 'ticket_add',
    'ticket' : {
        'ticket_number' : '11'
        'date': formatted_date
    }
}

response = myBackdoor.update(id='abc123', data=data)
```

And that's it for adding a ticket! As always, its important to check the response variable after submitting your request.


## Examples Credit
The examples utilized in this section are heavily derived from the Pycrits PATCH examples (https://github.com/crits/crits/wiki/Authenticated-API#submitting-a-patch-request-with-python-requests) with the intention of showing the user how Pycrits correlates with the traditional method of making a request to the Authenticated API.
