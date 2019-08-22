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

```javascript
"message": {
   "caregiver": {
     "firstName": "Juan",
      "lastName": "Tenorio"
    },
   "work_item": "Location Zuid",
   "organization": "De Linde",
   "start_time": "10 July 2019",
   "end_time": "11 July 2019",
   "duration": 120,
   "status": "APPROVED"
}
```

```javascript
"message": {
   "caregiver": {
     "firstName": "99dbe318b30997d3d4152044c4ecf7bd37f9ef017b4b03d4174f54f6fdb8e422",
      "lastName": "99dbe318b30997d3d4152044c4ecf7bd37f9ef017b4b03d4174f54f6fdb8e422"
    },
   "work_item": "f74f1ffa992a2df0040a4c80bd89146a4befab1ff57122743542c840f24c63ba",
   "organization": "cbc6fed1dd7a274431b7e37e3f0a9ce3c8e6116111b83eefd51ecc339c26d98f",
   "start_time": "10 July 2019",
   "end_time": "11 July 2019",
   "duration": 120,
   "status": "APPROVED"
}

"encryptedFields": [
    {
      "field": "firstName",
      "hash": "99dbe318b30997d3d4152044c4ecf7bd37f9ef017b4b03d4174f54f6fdb8e422",
      "salt": "142f46d14b03affe79bfc88553d5e53c",
      "algorithm": "sha256"
     },
     {
        "field": "lastName",
        "hash": "ea5612139e74191b8fc236ad1318b36589961a14c4e8e9860bb70e7c1470bc4e",
        "salt": "1664641f62741d45fe542f9569b3d7a7",
        "algorithm": "sha256"
        },
        {
         "field": "work_item",
         "hash": "f74f1ffa992a2df0040a4c80bd89146a4befab1ff57122743542c840f24c63ba",
         "salt": "016f05dea64bd39f53f2686234a4f916",
         "algorithm": "sha256"
        },
        {
         "field": "organization",
         "hash": "cbc6fed1dd7a274431b7e37e3f0a9ce3c8e6116111b83eefd51ecc339c26d98f",
         "salt": "ff412f8350d3eefc346c500e2fb792b7",
         "algorithm": "sha256"
        }
    ]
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







