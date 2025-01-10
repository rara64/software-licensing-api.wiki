# Welcome to the Software Licensing API wiki!
**List of basic endpoints:**

| Endpoint                | Description                                                                                                 |
| ----------------------- | ----------------------------------------------------------------------------------------------------------- |
| `GET /`                | A way to check if the API works                                                                             |
| `GET /users`<br>`POST /users` | CRUD operations for users <br> `GET`: List users <br> `POST`: Create a user <br> (Other methods: `PUT`, `DELETE`) |
| `GET /licenses`<br>`POST /licenses` | CRUD operations for licenses <br> `GET`: List licenses <br> `POST`: Create a license <br> (Other methods: `PUT`, `DELETE`) |
| `GET /checksums`<br>`POST /checksums` | CRUD operations for checksums <br> `GET`: List checksums <br> `POST`: Create a checksum <br> (Other methods: `PUT`, `DELETE`) |
| `POST /auth`            | Authentication endpoint                                                                                     |
| `POST /activate`        | Endpoint to activate a software license                                                                    |
-   [**Endpoints**](https://github.com/rara64/software-licensing-api/wiki/endpoints)
    -  [API Check](https://github.com/rara64/software-licensing-api/wiki/endpoints#api-check)
    -  [Authenticate](https://github.com/rara64/software-licensing-api/wiki/endpoints#authenticate)
    -  [Activate a software license](https://github.com/rara64/software-licensing-api/wiki/endpoints#activate-a-software-license)
    -  [Users Collection](https://github.com/rara64/software-licensing-api/wiki/endpoints#users-collection)
    -  [Licenses Collection](https://github.com/rara64/software-licensing-api/wiki/endpoints#licenses-collection)
    -  [Checksums Collection](https://github.com/rara64/software-licensing-api/wiki/endpoints#checksums-collection)
-   [**.env File**](https://github.com/rara64/software-licensing-api/wiki/.env-File)
    -  [Configuration Variables](https://github.com/rara64/software-licensing-api/wiki/.env-File#configuration-variables)
       - [MongoDB configuration](https://github.com/rara64/software-licensing-api/wiki/.env-File#mongodb-configuration)
       - [Authentication & Security](https://github.com/rara64/software-licensing-api/wiki/.env-File#authentication--security)
       - [Licensing Keys](https://github.com/rara64/software-licensing-api/wiki/.env-File#licensing-keys)
     - [Sample .env](https://github.com/rara64/software-licensing-api/wiki/.env-File#sample-env-file)
