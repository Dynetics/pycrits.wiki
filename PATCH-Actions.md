## Common PATCH Actions

This page is a W.I.P, however the intention of this page is to eventually develop our documentation to a point where the user is no longer required to view CRITs source code to successfully submit PATCH (update) actions. NOTE: This information is not guaranteed to be correct, but should simply be used as reference material. For more information from the offical CRITs Authenticated API see: (https://github.com/crits/crits/wiki/Authenticated-API#common-patch-actions-for-all-tlos)

<br>

### 'action_add'
Parameters: 1 
* 'tlo_action' - Dictionary containing various keys (defined below)

Dict: 'tlo_action':

| Key              | Type     |
|------------------|----------|
| 'action_type'    | str?     |
| 'active'         | ?        |
| 'begin_date'     | datetime |
| 'end_date'       | datetime |
| 'performed_date' | datetime |
| 'reason'         | str      |


<br>

### 'action_remove'
Parameters: 2
* 'date' - Date of the action to remove (datetime)
* 'action_type' - Name of the action to remove (str)

<br>

### 'action_update'
Parameters: 1
* 'tlo_action' - Dictionary containing various keys (defined in 'action_add')


<br>

### 'add_releasability'
Parameters: 1
* 'name' - The source to add releasability for (str)


<br>

### 'add_object'
??


<br>

### 'description_update'
Parameters: 1
* 'description' - The description to use


<br>

### 'forge_relationship'
Parameters: 5
* 'right_type' - Type of the second TLO (str)
* 'right_id' - ID of the second tlo (str)
* 'rel_type' - Relationship type to create (str)
* 'rel_confidence' - Confidence in the relationship (unknown, low, medium, high)
* 'rel_reason' - Reason for adding relationship; (str, optional)

<br>

### 'run_service'
??



<br>

### 'source_add_update'
'Add or update a source for a top-level object'

Parameters: 4
* 'action_type' - One of either 'add' or 'update' (str) 
* 'source' - "Name of the source" (str)
* 'method' - "The method of data acquisition for the source." (str) (May not be req)
* 'reference' - "The reference to the data for the source." (str) (May not be req)

<br>

### 'source_remove'
Parameters: 2
* 'name' - The name of the source (str)
* 'date' - The date of the instance to remove (datetime)


<br>

### 'status_update'
Parameters: 1
* 'value' - The status to set it to (str)(Default = 'In Progress')


<br>

### 'ticket_add'
Parameters: 1
* 'ticket' - Dict containing various keys (defined below)

Dict 'ticket':

| Key              | Type     |
|------------------|----------|
| 'date'           |datetime  |
| 'ticket_number'  | string   |


<br>


### 'ticket_update'
Parameters: 1
* 'ticket' - Dict containing various keys (defined in ticket_add)


<br>

### 'ticket_remove'
Parameters: 1
* 'ticket' - Dict containing various keys (defined in ticket_add)


<br>
<br>

## Actor PATCH Actions
These patch actions are specific to the Actor TLO
<br>

### 'update_actor_tags'
Parameters: 2
*'tag_type' - Type of tag we're updating (str)
*'tags' - The tags we are setting (str)

<br>

### 'attribute_actor_identifier'
Parameters: 3
* 'identifier_type' - The Actor Identifier Type (str)
* 'identifier' - The identifier (str)
* 'confidence' - Confidence Level (str, optional)

<br>

### 'set_indicator_confidence' 
Parameters: 2
* 'identifer' - The Actor Identifier ObjectId
* 'confidence' - Confidence level (str)

<br>

### 'remove_attribution'
Parameters: 1
* 'identifer' - The Actor Identifier ObjectId (str)

<br>

### 'set_actor_name'
Parameters: 1
* 'name' - The new name

<br>

### 'update_actor_alias'
Parameters: 1
* 'aliases' - The aliases we are setting (list)

<br>


## Indicator PATCH Actions
These patch actions are specific to the Indicator TLO

<br>

### 'activity_add'
Parameters: 1
* 'activity' - "The activity information" - dict 

Dict 'activity' values:

| Key              | Type     |
|------------------|----------|
| 'start_date'     | datetime |
| 'end_date'       | datetime |
| 'description'    | str      |
| 'date'           | datetime |

<br>

### 'activity_remove'
Parameters: 1
* 'date' - The datetime of the activity to remove (datetime)

<br>


### 'activity_update'
Parameters: 1
* 'activity' - "The activity information" - dict (defiened in activity_add)


<br>

### 'ci_update'
Parameters: 2
* 'ci_type' - What we are updating (str confidence or impact)
* 'value' - str ("unknown", "benign", "low", "medium", "high")

<br>

### 'set_indicator_attack_type'
??

<br>

### 'set_indicator_threat_type'
??

<br>

## Signature PATCH Actions
These patch actions are specific to the Signature TLO

<br>

### 'update_dependency'
Parameters: 2
* 'dep' - List of new dependencies (list)
* 'append' - Should be appended to current list (bool)

<br>

### 'update_max_version'
Parameters: 1
* 'data_type_max_version' - The new max version to use (str)

<br>

### 'update_min_version'
Parameters: 1
* 'data_type_min_version' - The new min version to use (str)

<br>

### 'update_signature_data'
Parameters: 1
* 'data' - The new signature value to use (str)

<br>

### 'update_signature_type'
Parameters: 1
* 'data_type' - The data type to set (str)

<br>

### 'update_title'
Parameters: 1
* 'title' - The new signature title to use (str)











