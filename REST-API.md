This page details the interface between the Client software (running in the patients/carers home) and the server software.

The following REST APIs will be available on the server:

URI | HTTP Method | Data | Operation | Description
:-- | :--: | :--: | :--: | :--:
`/users/register` | POST | user | create | Create a new user
`/users` | GET | [User](https://github.com/element14/nocturne/wiki/JSON-Schema---User) | retrieve | Get all users
`/users/{useremail}` | GET | user | retrieve | Get information about user {useremail}
`/users` | POST | user | update | Update a users details
`/users/connect/` | POST | user_connect | create | Connect two users via their email addresses
`/users/connect/status` | GET | user_connect | retrieve | Get the status of a connection request
`/alerts/send` | POST | alert | create | Send an alert
`/alerts/respond` | POST |       | create | Send a response to an alert
`/alerts/to/{useremail}` | GET | alert | retrieve | get all alerts sent to user {useremail}
`/alerts/from/{useremail}` | GET | alert | retrieve | get all alerts sent from user {useremail}
`/sensors/reading` | POST | sensor_reading | create | create a new  sensor reading
`/sensors/reading/{useremail}` | GET | sensor_reading | retrieve | gets the sensor readings for user {useremail}

----

To pass objects to or retrieve objects from the server, the objects will be encoded as JSON objects.
The advantage of JSON over XML is that it is slightly smaller and therefore the amount of data that needs to be distributed over the network is lessened.

----

Each object will have a [JSON Schema](http://tools.ietf.org/html/draft-zyp-json-schema-04) to define how it will be converted to/from JSON.

----


