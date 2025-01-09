- `/`
  - `GET` (No authentication required)
    - Response (`200` OK):
    ```json
    {
      "message": "API is up and running!"
    }
    ```

- `/users`
  - `GET` (Requires authentication)
    - `/users` (Admin Only)
      -  Response (`200` OK):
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
    - `/users?email=<email>` (Admin Only)
      - Response (`200` OK):
      ```json
      [
        {
          "_id": "<user_id>",
          "username": "<username>",
          "email": "<email>"
        },
        // ... more users matching the email
      ]
      ```
    - `/users?username=<username>` (Admin Only)
      - Response (`200` OK):
      ```json
      [
        {
          "_id": "<user_id>",
          "username": "<username>",
          "email": "<email>"
        },
        // ... more users matching the username
      ]
      ```
    - `/users/me`
      - Response (`200` OK):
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
    - `/users/me/email`
      - Response (`200` OK):
      ```json
      {
        "email": "<email>"
      }
      ```
    - `/users/me/username`
      - Response (`200` OK):
      ```json
      {
        "username": "<username>"
      }
      ```
    - `/users/me/licenses`
        - Response (`200` OK):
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
    - `/users/<user_id>`
      - Response (`200` OK):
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
    - `/users/<user_id>/email`
      - Response (`200` OK):
      ```json
      {
        "email": "<email>"
      }
      ```
    - `/users/<user_id>/username`
      - Response (`200` OK):
      ```json
      {
        "username": "<username>"
      }
      ```
    - `/users/<user_id>/licenses`
      - Response (`200` OK):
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
  - `POST` (Admin Only)
    - `/users`
      - Request Body: `{ "username": "", "password": "", "email": "" }`
      - Response (`201` Created):
      ```json
      {"message": "User was successfully added."}
      ```
  - `DELETE` (Admin Only)
    - `/users/<user_id>`
      - Response (`200` OK):
      ```json
      {"message": "User was successfully deleted."}
      ```
  - `PATCH`
    - `/users/<user_id>` (Admin Only)
      - Request Body: `{ "email": "", "password": "", "username": "", "otp": "" }`
        - (OTP is required if 2FA is enabled for the admin user and we want to modify the admin details)
      - Response (`200` OK):
      ```json
      {"message": "User details were successfully updated."}
      ```
    - `/users/me`
      - Request Body: `{ "email": "", "password": "" }`
        - (Users can change only their own email or password)
      - Response (`200` OK):
      ```json
      {"message": "User details were successfully updated."}
      ```

- `/licenses`
  - `GET` (Requires authentication)
    - `/licenses` (Admin Only)
        - Response (`200` OK):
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
    - `/licenses?user_id=<user_id>` (Admin Only)
        - Response (`200` OK):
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
          // ... more licenses assigned to the specified user
        ]
        ```
    - `/licenses?user_id=me`
        - Response (`200` OK):
        ```json
        [
          {
            "_id": "<license_id>",
            "license_key": "<license_key>",
            "user_id": "<your_user_id>",
            "issued_at": "<date_time>",
            "binded_hardware_id": "<hardware_id>",
            "last_activated_at": "<date_time>"
          },
          // ... more licenses assigned to you
        ]
        ```
    - `/licenses/<license_id>`
        - Response (`200` OK):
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
    - `/licenses/<license_id>/binded_hardware_id`
        - Response (`200` OK):
        ```json
        {
          "binded_hardware_id": "<hardware_id>"
        }
        ```
    - `/licenses/<license_id>/license_key`
        - Response (`200` OK):
        ```json
        {
          "license_key": "<license_key>"
        }
        ```
    - `/licenses/<license_id>/user_id`
        - Response (`200` OK):
        ```json
        {
          "user_id": "<user_id>"
        }
        ```
    - `/licenses/<license_id>/issued_at`
        - Response (`200` OK):
        ```json
        {
          "issued_at": "<date_time>"
        }
        ```
    - `/licenses/<license_id>/last_activated_at`
        - Response (`200` OK):
        ```json
        {
          "last_activated_at": "<date_time>"
        }
        ```
  - `POST` (Admin Only)
    - `/licenses`
      - Request Body: `{ "user_id": "" }`
      - Response (`201` Created):
      ```json
      {"message": "License was successfully generated.", "data": "<license_key>"}
      ```
  - `DELETE` (Admin Only)
    - `/licenses/<license_id>`
      - Response (`200` OK):
      ```json
      {"message": "License was successfully deleted."}
      ```
  - `PATCH` (Admin Only)
    - `/licenses/<license_id>`
      - Request Body: `{ "user_id": "", "binded_hardware_id": "" }`
      - Response (`200` OK):
      ```json
      {"message": "License was successfully updated."}
      ```

- `/checksums`
  - `GET` (Requires authentication)
    - `/checksums`
      - Response (`200` OK):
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
    - `/checksums?software_version=<software_version>`
      - Response (`200` OK):
      ```json
      {
        "_id": "<checksum_id>",
        "checksum": "<checksum>",
        "software_version": "<software_version>"
      }
      ```
    - `/checksums?checksum=<checksum>`
      - Response (`200` OK):
      ```json
      {
        "_id": "<checksum_id>",
        "checksum": "<checksum>",
        "software_version": "<software_version>"
      }
      ```
    - `/checksums/<checksum_id>`
      - Response (`200` OK):
      ```json
      {
        "_id": "<checksum_id>",
        "checksum": "<checksum>",
        "software_version": "<software_version>"
      }
      ```
    - `/checksums/<checksum_id>/checksum`
      - Response (`200` OK):
      ```json
      {
        "checksum": "<checksum>"
      }
      ```
    - `/checksums/<checksum_id>/software_version`
      - Response (`200` OK):
      ```json
      {
        "software_version": "<software_version>"
      }
      ```
  - `POST` (Admin Only)
    - `/checksums`
      - Request Body: `{ "checksum": "", "software_version": "" }`
      - Response (`201` Created):
      ```json
      {"message": "Checksum entry was successfully created."}
      ```
  - `DELETE` (Admin Only)
    - `/checksums/<checksum_id>`
      - Response (`200` OK):
      ```json
      {"message": "Checksum entry was successfully deleted."}
      ```
  - `PATCH` (Admin Only)
    - `/checksums/<checksum_id>`
      - Request Body: `{ "checksum": "", "software_version": "" }`
      - Response (`200` OK):
      ```json
      {"message": "Checksum was successfully updated."}
      ```

- `/activate`
  - `POST` (Requires authentication)
    - `/activate`
      - Request Body: `{ "hardware_spec1":"", "hardware_spec2":"", "hardware_spec3":"", "hardware_spec4":"", "hardware_spec5":"", "license_key":"" }`
      - Response (`200` OK):
      ```json
      {"message":"License was successfully binded and activated.", "data": "<signed_license>"}
      ```

- `/auth`
  - `POST`
    - `/auth`
      - Request Body: `{ "username":"", "password":"", "otp":"" }`
        - (OTP is only required if 2FA is enabled for admin user)
      - Response (`200` OK):
      ```json
      {"message": "Token was successfully generated.", "data": "<your_jwt_token>"}
      ```