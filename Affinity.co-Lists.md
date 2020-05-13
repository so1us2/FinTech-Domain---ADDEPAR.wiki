Lists

Lists are the primary data structure that you can interact with in Affinity. Each list manages a collection of either people or organizations. We call people or organizations “entities”.

A list in Affinity is easily represented as a spreadsheet. The rows of the spreadsheet are the list entries, and each list entry corresponds to a single person in a list of people, or organization in a list of organizations.

Lists in Affinity can also have any number of custom attributes. These attributes allow you to fully customize your workflow and model the data for your use case. We call these attributes “fields”, and each fields represents a column in the spreadsheet representation.

As a simple example: A list called “Important People” might have 25 people in it. Two of the columns in the sheet could be “Title” and “Industry”.

This list would have 25 “list entries”. Each list entry would be associated with a single person entity. Furthermore, the list would have two “fields” with the names “Title” and “Industry”.

LISTSHELL COMMAND EXAMPLE

Example Response
{
  "id": 450,
  "type": 0,
  "name": "My List of People",
  "public": true,
  "owner_id": 38706,
  "list_size": 67
}

The List Resources

Attribute	Type	Description
id	integer	The unique identifier of the list object.
type	integer	The type of the entities contained within the list. A list can contain people or organizations, but not both.
name	string	The title of the list that is displayed in Affinity.
public	boolean	If the list is publicly accessible to all users in your team, this is true. Otherwise, this is false.
owner_id	integer	The unique id of the internal person who created this list.
list_size	integer	The number of list entries contained within the list.

List types

List Type	Value	Description
person	0	Type specifying a list of people.
organization	1	Type specifying a list of organizations.

GET ALL LISTS 

GET /lists

Returns a collection of all the lists visible to you.

Parameters

None

Returns

An array of all the list resources for lists visible to you. Each list resource in the array includes the id, name, and type (refer to the list resource above for further help).

GET ALL LISTS SHELL COMMAND

Example Request
# Returns an array of all lists that you have access to.
curl "https://api.affinity.co/lists" -u :<API-KEY>
Example Response
[
  {
    "id": 450,
    "name": "My List of People",
    "type": 0,
  },
  {
    "id": 383,
    "name": "My List of Organizations",
    "type": 1,
  },
  ...
]

GET A SPECIFIC LIST

GET /lists/{list_id}

Gets the details for a specific list given the existing list id.

Path Parameters

Parameter	Type	Required	Description
list_id	integer	true	The unique id of the list object to be retrieved.
Returns

The details of the list resource corresponding to the list id specified in the path parameter. These details include an array of the fields that are specific to this list. An appropriate error is returned if an invalid list is supplied.

GET A SPECIFIC LIST SHELL COMMAND

Example Request
# Returns the list with the specified `list_id`
curl "https://api.affinity.co/lists/450" -u :<API-KEY>
Example Response
{
  "id": 450,
  "type": 0,
  "name": "My List of People",
  "public": true,
  "owner_id": 38706,
  "list_size": 67
  "fields": [
    {
      "id": 1625,
      "name": "Status",
      "value_type": 7,
      "allows_multiple": false,
      "dropdown_options": [
        {
          "id": 886,
          "text": "Interested",
          "rank": 1,
          "color": 0
        }
      ]
    },
    {
      "id": 1626,
      "name": "Owners",
      "value_type": 0,
      "allows_multiple": true,
      "dropdown_options": [],
    },
    ...
  ]
}

The List Entries

The List Entries Resources

Each list comprises a number of entries. Each list entry has a creator, a list that it belongs to, and the underlying entity it represents depending on the type of the list (people or organizations).

Operations like adding and removing entities from a list can be accomplished using the list entry abstraction.

Note: Although list entries correspond to rows in an Affinity spreadsheet, the values associated with the entity are not stored inside the list entry resource. If you are trying to update, create, or delete a value in one of the custom columns for this list entry, please refer to the Field Values section. The list entry API is only used for getting, adding, or removing entities from a list. It does not handle updating individual cells in columns.

Attribute	Type	Description
id	integer	The unique identifier of the list entry object.
list_id	integer	The unique identifier of the list on which the list entry resides.
creator_id	integer	The unique identifier of the user who created the list entry. If you create a list entry through the API, the user corresponding to the API token will be the creator by default.
entity_id	integer	The unique identifier of the entity corresponding to the list entry.
entity	object	Object containing entity-specific details like name, email address, domain etc. for the entity corresponding to entity_id.
created_at	datetime	The time when the list entry was created.

List Entry Shell Command Example

Example Response
{
  "id": 16367,
  "list_id": 450,
  "creator_id": 38706,
  "entity_id": 287125,
  "entity": {
    "type": 1,
    "first_name": "John",
    "last_name": "Doe",
    "primary_email": "jdoe@jdoe.com",
    "emails": ["jdoe@jdoe.com", "jdoe2@jdoe2.com"]
  },
  "created_at": "2017-01-16 16:34:03 -0800"
}

Get all list entries 

GET /lists/{list_id}/list-entries

If no page size is specified, fetches all the list entries in the list with the supplied list id. If a page size is specified, fetches up to that number of list entries in the list with the supplied list id.

Path Parameters

Parameter	Type	Required	Description
list_id	integer	true	The unique id of the list whose list entries are to be retrieved.
page_size	integer	false	How many results to return per page. (Default is to return all results.)
page_token	string	false	The next_page_token from the previous response required to retrieve the next page of results.

Returns

If the page_size is not passed in as a parameter, an array of all the list entry resources corresponding to the provided list will be returned. If the page_size is passed in as a parameter, an object with two fields: list_entries and next_page_token are returned. list_entries maps to an array of up to page_size list entries. next_page_token includes a token to be sent along with the next request as the page_token parameter to fetch the next page of results. Each list entry in the both cases includes all the attributes as specified in the list entry resource section above. [List Entry Resources](https://api-docs.affinity.co/#the-list-entry-resource)

SHELL COMMAND RESPONSE EXAMPLES

Example Response
[
  {
    "id": 64608,
    "list_id": 222,
    "creator_id": 287843,
    "entity_id": 62034,
    "created_at": "2017-05-04 10:44:31 -0700",
    "entity": {
      "type": 0,
      "first_name": "Affinity",
      "last_name": "Team",
      "primary_email": "team@affinity.co",
      "emails": [
        "team@affinity.co"
      ],
    },
  },
  {
    "id": 53510,
    "list_id": 222,
    "creator_id": 38596,
    "entity_id": 241576,
    "created_at": "2017-02-22 15:22:21 -0800",
    "entity": {
      "type": 0,
      "first_name": "John",
      "last_name": "Doe",
      "primary_email": "jdoe@stanford.edu",
      "emails": [
        "jdoe@stanford.edu"
      ],
    },
  },
  ...
]
Example Response with Pagingation
{
  "list_entries": [
    {
      "id": 64608,
      "list_id": 222,
      "creator_id": 287843,
      "entity_id": 62034,
      "created_at": "2017-05-04 10:44:31 -0700",
      "entity": {
        "type": 0,
        "first_name": "Affinity",
        "last_name": "Team",
        "primary_email": "team@affinity.co",
        "emails": [
          "team@affinity.co"
        ],
      },
    },
    {
      "id": 53510,
      "list_id": 222,
      "creator_id": 38596,
      "entity_id": 241576,
      "created_at": "2017-02-22 15:22:21 -0800",
      "entity": {
        "type": 0,
        "first_name": "John",
        "last_name": "Doe",
        "primary_email": "jdoe@stanford.edu",
        "emails": [
          "jdoe@stanford.edu"
        ],
      },
    },
    ...
  ],
  "next_page_token": "eyJwYXJhbXMiOnsidGVybSI6IiJ9LCJwYWdlX3NpemUiOjUsIm9mZnNldCI6MTB9"
}


GET A SPECIFIC LIST ENTRY

GET /lists/{list_id}/list-entries/{list_entry_id}

Fetches a list entry with a specified id.

Path Parameters

Parameter	Type	Required	Description
list_id	integer	true	The unique id of the list that contains the specified list_entry_id.
list_entry_id	integer	true	The unique id of the list entry object to be retrieved.

Returns

The list entry object corresponding to the list_entry_id.

SHELL COMMAND EXAMPLE 

Example Request
curl "https://api.affinity.co/lists/450/list-entries/16367" -u :<API-KEY>
Example Response
{
  "id": 53510,
  "list_id": 222,
  "creator_id": 38596,
  "entity_id": 241576,
  "created_at": "2017-02-22 15:22:21 -0800",
  "entity": {
    "type": 0,
    "first_name": "John",
    "last_name": "Doe",
    "primary_email": "jdoe@stanford.edu",
    "emails": ["jdoe@stanford.edu"]
  }
}


CREATE A NEW LIST ENTRY

POST /lists/{list_id}/list-entries

Creates a new list entry in the list with the supplied list id.

Note: A list can contain the same entity multiple times. Depending on your use case, before you add an entry, you might want to make sure that it does not exist in the list already.

Path Parameters

Parameter	Type	Required	Description
list_id	integer	true	The unique id of the list whose list entries are to be retrieved.
entity_id	integer	true	The unique id of the entity (person, organization, or opportunity) to add to this list.
creator_id	integer	false	The id of a Person resource who should be recorded as adding the entry to the list. Must be a person who can access Affinity. If not provided the creator defaults to the owner of the API key.

Returns

The list entry resource that was just created through this request.

Shell Command List Entry Examples 

Shell Command Example Request
curl "https://api.affinity.co/lists/450/list-entries" \
   -u :<API-KEY> \
   -d entity_id=38706
Shell Command Example Response
{
  "id": 53510,
  "list_id": 222,
  "creator_id": 38596,
  "entity_id": 241576,
  "created_at": "2017-02-22 15:22:21 -0800",
  "entity": {
    "type": 0,
    "first_name": "John",
    "last_name": "Doe",
    "primary_email": "jdoe@stanford.edu",
    "emails": ["jdoe@stanford.edu"]
  }
}

Delete a specific list entry

DELETE /lists/{list_id}/list-entries/{list_entry_id}

Deletes a list entry with a specified list_entry_id.

Note:

This will also delete all the field values, if any, associated with the list entry. Such field values will only exist in fields specific to this list.
If the list entry belongs to an Opportunity list, then the opportunity that the list entry is associated with will also be deleted.
Path Parameters

Parameter	Type	Required	Description
list_id	integer	true	The unique id of the list that contains the specified list_entry_id.
list_entry_id	integer	true	The unique id of the list entry object to be deleted.
Returns

The JSON object {"success": true}.

SHELL COMMAND EXAMPLES TO DELETE A SPECIFIC LIST ENTRY

SHELL COMMAND Example Request

curl "https://api.affinity.co/lists/450/list-entries/56517" \
   -u :<API-KEY> \
   -d entity_id=38706 \
   -X "DELETE"

SHELL COMMAND Example Response

{ "success": true }

Persons

The persons API allows you to manage all the contacts of your organization. These people include anyone your team has ever been in email communications or meetings with, and all the people that your team has added to Affinity either manually or through the API. Affinity’s data model also guarantees that only one person in your team’s shared contact list has a given email address.

Note:

If you are looking to add or remove a person from a list, please check out the List Entries section of the API.
If you are looking to modify a person’s field values (one of the cells on Affinity’s spreadsheet), please check out the Field Values section of the API. [FIELD VALUES SECTION API ](https://api-docs.affinity.co/#field-values)

Field Values Section located here! 

Field values are displayed in Affinity as the data in the cells of an Affinity spreadsheet.

As an example for how a field value is created:

Assume there exists a list of people called “Business Development Leads”.
A custom field called “Deal Size” is created on this list. Fields are visually displayed as columns.
A person X is added to this list. This action creates a list entry for this person.
A value, 50,000, is entered in the cell corresponding to person X in the Deal Size column.
50,000 is now a field value tied to the list entry corresponding to person X, and the “Deal Size” field.
Note:

By default, Affinity creates some fields for you automatically. These include Location, Industry, Job Titles, and more.