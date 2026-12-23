![423044779-72aed2b2-1c40-4f12-a5d0-861537de98be](https://github.com/user-attachments/assets/6a89dc29-0895-4ca6-ba96-25e465016746)

***
***

# RESTful web service:

* Consists of a set of RESTful APIs.
  - resides in the web-layer along with their validators, transformers and error handlers.

* Each API contains a set of RESTful endpoints which are responsible of handling required business CRUD operations over primary db entities.

## Guideline on [URI](https://en.wikipedia.org/wiki/URI) design per RESTful endpoint:

Used [request methods](https://en.wikipedia.org/wiki/HTTP#Request_methods): {POST, GET, PUT, DELETE}

Guide on [HTTP status code](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes).

### How to use HTTP request methods?

* **`POST`** [201 CREATED -> SUCCESS]
    - request to create a database object over the backend side
        - **URI:** 
          - /`<db-entity-name in plural form>`

* **`GET`** [200 OK -> SUCCESS]
    - request to fetch a database object using its id
        - **URI:** 
          - /`<db-entity-name in plural form>`/`{id}`
    - request to fetch sized data with query string usage
        - **URI:** 
          - /`<db-entity-name in plural form>?pageIndex=pageIndexValue`
            - `pageIndex`: numbering will start from 0 and will act as a cursor over the requested data
            - **Page size** is added as a configuration value in both backend and frontend sides

* **`PUT`** [204 NO_CONTENT -> SUCCESS]
    - request to update an existing database object over the backend side using its id
        - **URI:** 
          - /`<db-entity-name in plural form>`/`{id}`

* **`DELETE`** [204 NO_CONTENT -> SUCCESS]
    - request to delete an existing database object over the backend side using its id
        - **URI:** 
          - /`<db-entity-name in plural form>`/`{id}`

### Examples on representing nested resources:
  * **URI:** `/<db-entity-name in plural form>/{id}/<db-entity-name of the sub-resource in plural form>`
  * **URI:** `/<db-entity-name in plural form>/{id}/<db-entity-name of the sub-resource in plural form>/{id}`

Use `-` to separate the words of a long name as `user-profiles`, not `user_profiles` or `userProfiles` or `UserProfiles` or ...

***

[Template of the interface of a web service](https://github.com/muhamed-hassan/java-backend-program/wiki/Template-of-the-interface-of-a-web-service)

***

Notes on designing the [web layer](https://github.com/muhamed-hassan/safe_planet/wiki/Architecture-per-application).