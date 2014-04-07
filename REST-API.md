This page details the interface between the Client software (running in the patients/carers home) and the server software.

The following REST APIs will be available on the server:

URI | HTTP Method | Data | Operation | Description
:-- | :--: | :--: | :--: | :--:
`/users/register` | POST | user | create | Create a new user
`/users` | GET | user | retrieve | Get all users
`/users/{useremail}` | GET | user | retrieve | Get information about user {useremail}
`/users` | POST | user | update | Update a users details
`/users/connect/{useremail1}/with/{useremail2}` | POST | user | create | Connect {useremail1} with {useremail2}
`/alerts/send` | POST | alert | create | Send an alert
`/alerts/respond` | POST |       | create | Send a response to an alert
`/alerts/to/{useremail}` | GET | alert | retrieve | get all alerts sent to user {useremail}
`/alerts/from/{useremail}` | GET | alert | retrieve | get all alerts sent from user {useremail}
`/sensors/reading` | POST | sensor_reading | create | create a new  sensor reading


