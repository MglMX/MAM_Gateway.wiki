# MAM Gateway
System that helps to create and manage MAM Channels using an API. Users can create an account in the system to create channels and partially encrypt the information that is inside a message of the channel. JSON schemas can be use to standardize the messages that are inserted in a channel.

## Channels
MAM Channels are streams of data that live on the Tangle (IOTA's Distributed ledger). In order to create a channel a seed is needed. When creating a channel, the system will generate a seed and attach a first message to the channel indicating the owner of the channel, a description of the channel, URL of the schema that the channel follows if there is any, users of the system that has permission to access the encrypted information of the messages of the channel and timestamp of creation.

After the channel is created, the system will return a seed necessary to attach new messages to the channel.

There are two types of channels in the system:
* **Not restricted**: When the user indicates a secret password when creating a channel, the channel is considered not restricted. When this type of channel is created, users without an account in the system can read the messages of the channel using another application if they have the root of the message and the secret password.
* **Restricted**:When the user does not indicate a secret password when creating a channel, the channel is restricted. The system will generate a secret for it but it won't be given to the user. Therefore, the user will always have to use the system to attach new messages to the channel. In the same way, users that want to read a message need to use the system to get it and they will only be able to read it if they have permissions to do so. If the channel follows a schema, only messages that comply with the schema can be attached.

## Schemas
Schemas define the structure of the data that is inserted in a channel. Schemas are defined using [JSON-schema](http://json-schema.org/) specification. defining the structure of the data inserted in a message will be done using the specification JSON-schema. Using this specification it will be easy to verify that the data of a message complies to the specified schema.
Schemas are used 


## Users
Users can create an account using the following URI

`POST` `/users/register`

Users can login using 

`POST` `/users/login`

It will return a JSON Web Token that will identify the user in the next API calls. It is necessary to add the token as a header in the request:

`{'Authorization' : 'Bearer <GIVEN_TOKEN>}`








