# MAM Gateway
System that helps to create and manage MAM Channels using an API. Users can create an account in the system to create channels and partially encrypt the information that is inside a message of the channel. JSON schemas can be used to standardize the messages that are inserted in a channel.

The API reference can be found at [https://mglmx.github.io/MAM_Gateway/](https://mglmx.github.io/MAM_Gateway/)

## Channels
MAM Channels are streams of data that live on the Tangle (IOTA's Distributed ledger). In order to create a channel, a seed is needed. When creating a channel, the system will generate a seed and attach a first message to the channel indicating the owner of the channel, a description of the channel, URL of the schema that the channel follows if there is any, users of the system that has permission to access the encrypted information of the messages of the channel and timestamp of creation.

After the channel is created, the system will return a seed necessary to attach new messages to the channel.

There are two types of channels in the system:
* **Not restricted**: When the user indicates a secret password when creating a channel, the channel is considered not restricted. When this type of channel is created, users without an account in the system can read the messages of the channel using another application if they have the root of the message and the secret password.
* **Restricted**: When the user does not indicate a secret password when creating a channel, the channel is restricted. The system will generate a secret for it but it won't be given to the user. Therefore, the user will always have to use the system to attach new messages to the channel. In the same way, users that want to read a message need to use the system to get it and they will only be able to read it if they have permissions to do so. If the channel follows a schema, only messages that comply with the schema can be attached.

## Schemas
Schemas define the structure of the data that is inserted in a channel. Schemas are defined using [JSON-schema](http://json-schema.org/) specification. When a restricted channel is created specifying a schema, only messages that comply with the schema can be inserted in that channel. 

```javascript
{ 
    "$schema": "http://json-schema.org/schema#",
    "$id": "http://mam-gateway.com/schemas/time-registration.healthcare.schema.json",
    "title": "Time registration",
    "description": "Time that a student has worked for a healthcare organization",
    "type": "object",
    "definitions": {
        "caregiver" : {
            "type":"object",
            "description": "Person who provided care to the work item",
            "properties": {
                "firstName": {"type":"string"},
                "lastName" : {"type": "string"}
            },
            "required":["firstName","lastName"]
        }
    },
    "properties": {
        "caregiver":{
            "$ref" : "#/definitions/caregiver"
        },
        "work_item":{
            "type":"string",
            "description": "Patient or Location where the care was given"
        },
        "organization":{
            "type":"string",
            "description": "Name of the organization"
        },
        "start_time":{
            "type":"string",
            "description": "Date and time when the caregiver started giving care to the work item"
        },
        "end_time":{
            "type":"string",
            "description": "Date and time when the caregiver finished giving care to the work item"
        },
        "duration":{
            "type":"number",
            "description": "Time in minutes spent giving care"

        },
        "notes":{
            "type":"string",
            "description": "Comments made by the manager who approved this timelog"
        },
        "encrypted":{
            "description" : "Constant array of properties that need to be encrypted before inserting in a channel",
            "const" : ["caregiver","work_item","organization"]
        }
    },
    "required": ["caregiver","work_item","organization","start_time","end_time","duration"]
 }
```



This is an example of schema:
```javascript
{
"$schema": "http://json-schema.org/schema#",
"$id": "http://localhost:3000/schemas/test-schema.json",
"title": "Test schema",
"description": "This is an example schema",
"type": "object",
"required" : ["firstName"],
"properties": {
    "firstName": { "type": "string" },
    "age": { "type": "number", "minimum": 3 }
  }

}
```

The following message would be valid:
```javascript
data:{
  firstName : "Alice",
  age: 33
}
```
On the other hand, this message would be invalid because it does not have required property firstName:
```javascript
data:{
  name : "Alice",
  age: 33
}
```
To indicate properties of the message that should be encrypted by the system, a field called _encrypted_ should be added as an array of attributes:
```javascript
{
"$schema": "http://json-schema.org/schema#",
"$id": "http://localhost:3000/schemas/test-schema.json",
"title": "Test schema",
"description": "This is an example schema",
"type": "object",
"required" : ["firstName"],
"properties": {
    "firstName": { "type": "string" },
    "age": { "type": "number", "minimum": 3 }
    "encrypted":{
            "description" : "Constant array of properties that need to be encrypted before inserting in a channel",
            "const" : ["firstName"]
        }
  }

}
```

This will result in the message inserted in the channel with the field _firstName_ encrypted. Example:
```javascript
data:{
  firstName : "4edbfc1d0e8b42c3c4392da06dfb442dd6d66542a207487464532c7cc6f2ae50",
  age: 33
}
```
This is the response when a user with permissions request the message.

```javascript
data:{
  firstName : "Alice",
  age: 33
},
encryptedFields: [
  {
   field: "firstName",
   hash: "4edbfc1d0e8b42c3c4392da06dfb442dd6d66542a207487464532c7cc6f2ae50",
   salt: "0b889f4d6acc6e53b0997e1bd4646898",
   algorithm: "sha256"
  }
]
```

## Permissions and references
When creating a channel, it is possible to indicate which users have permissions to read the messages of the channel. The users are indicated with a field _permissions_ in the request containing their IDs. It is also possible to indicate which group of users can get permission to read certain messages of the channel when a reference to a message is made.

When attaching a message to a channel, it is possible to make a reference to a message of another channel. To do it, in the request there must be a property called _reference_ with properties _channel_ with the id of the channel that is going to be referenced and _root_ with the root of the message referenced.

![Channel example](https://github.com/MglMX/MAM_Gateway/raw/master/docs/img/Channel%20example.jpeg)

In the image above we can see an example of channel referencing. Alice creates a channel (#A) where she gives permission to Bob to read all the messages and make references to it. Alice indicates that only users of Group C can read referenced messages.
Bob creates a channel (#B) with permission to read the messages for Charlie. In one of the messages he makes a reference to message #A2 in Alice channel. Since Alice gave permission to users of group C to read referenced messages, and Charlie belongs to group C, now Charlie has permissions to read message #A2.


## Users
Users can create an account using the following URI

`POST` `/users/register`

Users can login using 

`POST` `/users/login`

It will return a JSON Web Token that will identify the user in the next API calls. It is necessary to add the token as a header in the request:

`{'Authorization' : 'Bearer <GIVEN_TOKEN>}`

### Groups
Users can belong to groups. Groups are used to provide permission to read referenced messages.







