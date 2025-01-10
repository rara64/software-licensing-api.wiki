# API Check
```http
GET /
```
Check if API is responding to requests.
* No Authentication required
* Response (`200` OK):
```json
{
  "message": "API is up and running!"
}
```
# Authenticate
```http
POST /auth
```
Authenticate in the API and acquire a JWT token.
> Requests to this endpoint are rate-limited per IP to prevent brute-forcing. You can define a per hour and per day limit using `AUTH_LIMITER_PER_HOUR` and `AUTH_LIMITER_PER_DAY` variables in `.env` file.
* No Authentication required
* Request Body: 
```json
{
  "username": "",
  "password": "",
  "otp": "" // 2FA Code - Only required for an admin user and only if 2FA is enabled
}
```
* Response (`200` OK):
```json
{
  "message": "Token was successfully generated.",
  "data": "<jwt_token>"
}
```
Use the returned JWT token in the Authentication Header when using protected endpoints.
> Tokens have an expiry date. You can define how long the token is valid by specifying the number of minutes using `TOKEN_KEEPALIVE_MINUTES` variable in `.env` file.
```http
Bearer <jwt_token>
```
# Activate a software license
```http
POST /activate
```
Activate a software license and acquire a signature of hardware details.
* Authentication Header required
* Request Body:
```json
{
  "hardware_spec1":"",
  "hardware_spec2":"",
  "hardware_spec3":"",
  "hardware_spec4":"",
  "hardware_spec5":"",
  "license_key":""
}
```
* Response (`200` OK):
```json
{
  "message": "License was successfully binded and activated.",
  "data": "<signature>"
}
```
# Users collection
Users collection stores all of the users using the software. Their accounts allow them to activate the software.
Each user entry consists of an username, password hash and an email address.

***

```http
GET /users
```
Get a list of all users in users collection.
* Authentication Header required
* **Admin user only**
* Response (`200` OK):
```json
[
  {
    "_id": "<user_id>",
    "username": "<username>",
    "email": "<email>"
  },
  // ... more users
]
```

***

```http
GET /users?username=<username>
GET /users?email=<email>
```
Get a list of all users in users collection matching the query in the URL.
* Authentication Header required
* **Admin user only**
* Response (`200` OK):
```json
[
  {
    "_id": "<user_id>",
    "username": "<username>",
    "email": "<email>"
  },
  // ... more users matching the username or email
]
```

***

```http
GET /users/me
```
Get information about yourself based on the user id in the JWT token payload.
User entry will be aggregated with licenses from the licenses collection so you can easily see a list of licenses attached to your account.
* Authentication Header required
* Response (`200` OK):
```json
{
  "_id": "<user_id>",
  "username": "<username>",
  "email": "<email>",
  "licenses": [
    {
      "_id": "<license_id>",
      "license_key": "<license_key>",
      "issued_at": "<date_time>",
      "binded_hardware_id": "<hardware_id>",
      "last_activated_at": "<date_time>"
    },
    // ... more licenses
  ]
}
 ```

***

```http
GET /users/me/username
GET /users/me/email
GET /users/me/licenses
```
Get specific detail from your user entry based on the user id in the JWT token payload.
* Authentication Header required
* Response (`200` OK):
```json
{
  "username": "<username>"
}
```
```json
{
  "email": "<email>"
}
```
```json
[
  {
    "_id": "<license_id>",
    "license_key": "<license_key>",
    "issued_at": "<date_time>",
    "binded_hardware_id": "<hardware_id>",
    "last_activated_at": "<date_time>"
  },
  // ... more licenses
]
```

***

```http
GET /users/<user_id>
```
Get a single user entry. User entry will be aggregated with licenses collection so you can easily see a list of licenses attached to the user id.
* Authentication Header required
* **Admin user only**
* Response (`200` OK):
```json
{
  "_id": "<user_id>",
  "username": "<username>",
  "email": "<email>",
  "licenses": [
    {
      "_id": "<license_id>",
      "license_key": "<license_key>",
      "issued_at": "<date_time>",
      "binded_hardware_id": "<hardware_id>",
      "last_activated_at": "<date_time>"
    },
    // ... more licenses
  ]
}
```

***

```http
GET /users/<user_id>/username
GET /users/<user_id>/email
GET /users/<user_id>/licenses
```
Get specific user entry detail based on the user id.
* Authentication Header required
* **Admin user only**
* Response (`200` OK):
```json
{
  "username": "<username>"
}
```
```json
{
  "email": "<email>"
}
```
```json
[
  {
    "_id": "<license_id>",
    "license_key": "<license_key>",
    "issued_at": "<date_time>",
    "binded_hardware_id": "<hardware_id>",
    "last_activated_at": "<date_time>"
  },
  // ... more licenses
]
```

***

```http
POST /users
```
Create a new user entry in the users collection.
* Authentication Header required
* **Admin user only**
* Request Body:
```json
{
  "username": "",
  "password": "",
  "email": ""
}
```
* Response (`201` Created):
```json
{
  "message": "User was successfully added."
}
```
***

```http
DELETE /users/<user_id>
```
Delete a user entry based on the user id.
* Authentication Header required
* **Admin user only**
* Response (`200` OK):
```json
{
  "message": "User was successfully deleted."
}
```
***
```http
PATCH /users/<user_id>
```
Update user entry details.
* Authentication Header required
* **Admin user only**
* Request Body:
```json
{
  "email": "",
  "password": "",
  "username": "",
  "otp": "" // 2FA Code - Only required if updating the admin user details and 2FA is enabled
}
```
* Response (`200` OK):
```json
{
  "message": "User details were successfully updated."
}
```
***
```http
PATCH /users/me
```
Update your user details. Users can only change their own email or password through this endpoint.
* Authentication Header required
* Request Body:
```json
{
  "email": "",
  "password": "",
  "otp": "" // 2FA Code - Only required if admin is updating its user details and 2FA is enabled
}
```
* Response (`200` OK):
```json
{
  "message": "User details were successfully updated."
}
```
# Licenses collection
Licenses collection stores all of the licenses assigned to users.
License entry consists of a license key, assigned user id, hardware id and dates regarding when license was issued and when it was last activated.

***

```http
GET /licenses
```
Get a list of all licenses in licenses collection.
* Authentication Header required
* **Admin user only**
* Response (`200` OK):
```json
[
  {
    "_id": "<license_id>",
    "license_key": "<license_key>",
    "user_id": "<user_id>",
    "issued_at": "<date_time>",
    "binded_hardware_id": "<hardware_id>",
    "last_activated_at": "<date_time>"
  },
  // ... more licenses
]
```
***
```http
GET /licenses?user_id=<user_id>
```
Get a list of all licenses matching the query in the URL.
* Authentication Header required
* **Admin user only**
* Response (`200` OK):
```json
[
  {
    "_id": "<license_id>",
    "license_key": "<license_key>",
    "user_id": "<user_id>",
    "issued_at": "<date_time>",
    "binded_hardware_id": "<hardware_id>",
    "last_activated_at": "<date_time>"
  },
  // ... more licenses assigned to the specific user id
]
```
***
```http
GET /licenses?user_id=me
```
Get a list of all licenses assigned to you based on the user id in the JWT token payload.
* Authentication Header required
* Response (`200` OK):
```json
[
  {
    "_id": "<license_id>",
    "license_key": "<license_key>",
    "user_id": "<user_id>",
    "issued_at": "<date_time>",
    "binded_hardware_id": "<hardware_id>",
    "last_activated_at": "<date_time>"
  },
  // ... more licenses assigned to you
]
```
***
```http
GET /licenses/<license_id>
```
Get a single license entry.
* Authentication Header required
* **Admin user only**
* Response (`200` OK):
```json
{
  "_id": "<license_id>",
  "license_key": "<license_key>",
  "user_id": "<user_id>",
  "issued_at": "<date_time>",
  "binded_hardware_id": "<hardware_id>",
  "last_activated_at": "<date_time>"
}
```
***
```http
GET /licenses/<license_id>/license_key
GET /licenses/<license_id>/user_id
GET /licenses/<license_id>/issued_at
GET /licenses/<license_id>/binded_hardware_id
GET /licenses/<license_id>/last_activated_at
```
Get license details.
* Authentication Header required
* **Admin user only**
* Response (`200` OK):
```json
{
  "license_key": "<license_key>"
}
```
```json
{
  "user_id": "<user_id>"
}
```
```json
{
  "issued_at": "<date_time>"
}
```
```json
{
  "binded_hardware_id": "<hardware_id>"
}
```
```json
{
  "last_activated_at": "<date_time>"
}
```
***
```http
POST /licenses
```
Issue a new license for a specific user id with a randomly generated license key.
* Authentication Header required
* **Admin user only**
* Request Body:
```json
{
  "user_id": ""
}
```
* Response (`201` Created):
```json
{
  "message": "License was successfully generated.",
  "data": "<license_key>"
}
```
***
```http
DELETE /licenses/<license_id>
```
Delete a license.
* Authentication Header required
* **Admin user only**
* Response (`200` OK):
```json
{
  "message": "License was successfully deleted."
}
```
***
```http
PATCH /licenses/<license_id>
```
Update license details.
* Authentication Header required
* **Admin user only**
* Request Body:
```json
{
  "user_id": "",
  "binded_hardware_id": ""
}
```
* Response (`200` OK):
```json
{
  "message": "License was successfully updated."
}
```
# Checksums collection
Checksums collection stores checksums of specific software versions.
You can use this endpoint to verify the software integrity before activating a license and providing a signature - this behaviour is not implemented in the demo app.

***

```http
GET /checksums
```
Get a list of checksums in the chekcums collection.
* Authentication Header required
* Response (`200` OK):
```json
[
  {
    "_id": "<checksum_id>",
    "checksum": "<checksum>",
    "software_version": "<software_version>"
  },
  // ... more checksums
]
```
***
```http
GET /checksums?checksum=<checksum>
GET /checksums?software_version=<software_version>
```
Get a list of checksum entries matching the query in the URL.
* Authentication Header required
* Response (`200` OK):
```json
[
  {
    "_id": "<checksum_id>",
    "checksum": "<checksum>",
    "software_version": "<software_version>"
  },
  // ... more checksums matching the query
]
```
***
```http
GET /checksums/<checksum_id>
```
Get a single checksum entry.
* Authentication Header required
* Response (`200` OK):
```json
{
  "_id": "<checksum_id>",
  "checksum": "<checksum>",
  "software_version": "<software_version>"
}
```
***
```http
GET /checksums/<checksum_id>/checksum
GET /checksums/<checksum_id>/software_version
```
Get checksum entry details.
* Authentication Header required
* Response (`200` OK):
```json
{
  "checksum": "<checksum>"
}
```
```json
{
  "software_version": "<software_version>"
}
```
***
```http
POST /checksums
```
Create a new checksum entry.
* Authentication Header required
* **Admin user only**
* Request Body:
```http
{ 
   "checksum": "",
   "software_version": ""
}
```
* Response (`201` Created):
```json
{
  "message": "Checksum entry was successfully created."
}
```
***
```http
DELETE /checksums/<checksum_id>
```
Delete a checksum entry.
* Authentication Header required
* **Admin user only**
* Response (`200` OK):
```json
{
  "message": "Checksum entry was successfully deleted."
}
```
***
```http
PATCH /checksums/<checksum_id>
```
Update checksum entry details.
* Authentication Header required
* **Admin user only**
* Request Body:
```json
{
   "checksum": "",
   "software_version": ""
}
```
* Response (`200` OK):
```json
{
  "message": "Checksum was successfully updated."
}
```