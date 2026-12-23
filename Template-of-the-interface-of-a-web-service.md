# Can be applied when designing RESTful web service(s) (providers) that are implemented as a set of RESTful endpoints:

- **Controller:** `ControllerName` [`Hint`](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/bind/annotation/RestController.html)
- **[HttpMethod](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Request_methods)** Endpoint-URI [`Hint`](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/bind/annotation/RequestMapping.html)
- **[Request:](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Request_syntax)**
  - [Query string](https://en.wikipedia.org/wiki/Query_string) if any: `key_1=value_1& ..& key_N=value_N` [`Hint`](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/bind/annotation/RequestParam.html)
    - key_1 => data type
    - ..
    - key_N => data type
  - [Body](https://en.wikipedia.org/wiki/HTTP#Body) as a [JSON](https://en.wikipedia.org/wiki/JSON) if any: `{fieldName_1: fieldDataType_1, .., fieldName_N: fieldDataType_N}` [`Hint`](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/bind/annotation/RequestBody.html)
    - Validation requirements per field if any: as a list
  - [Headers](https://en.wikipedia.org/wiki/List_of_HTTP_header_fields): as a list
  - [Media type](https://en.wikipedia.org/wiki/Media_type)
- **Transformer**
  - web-model <-> db-entity
- **[Response:](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Response_syntax)**
  - [Body](https://en.wikipedia.org/wiki/HTTP#Body) as a [JSON](https://en.wikipedia.org/wiki/JSON) if any: `{fieldName_1: fieldDataType_1, .., fieldName_N: fieldDataType_N}` [`Hint`](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/http/ResponseEntity.html)
  - [HttpStatus:](https://en.wikipedia.org/wiki/HTTP#Status_code) [`Hint`](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes) 
- **Data storage READ/ WRITE[[TX](https://en.wikipedia.org/wiki/Database_transaction)]** [`Hint`](https://docs.spring.io/spring-data/jpa/docs/current/reference/html/)
  - Details about required operations over the [data storage](https://github.com/muhamed-hassan/safe_planet/wiki/Data-storage-Guideline)
    - READ => No need to use DB transactions
    - WRITE => You have to use a DB transaction. [`Hint`](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/transaction/annotation/Transactional.html)
- **Semi data storage WRITE using [message brokers](https://en.wikipedia.org/wiki/Message_broker) => Used for asynchronous processing purposes AKA unblocking behavior to avoid holding end-user that uses frontend-channels 📱 💻 for a long time**
  - WRITE => You have to produce a message to a [message broker](https://en.wikipedia.org/wiki/Message_broker) to be processed later (Request/Reply Pattern).

***

Nice to check [this](https://en.wikipedia.org/wiki/Data_type) regarding data types.

***
***

![702209243-a2abe4fb-a5e9-430b-8163-dfb95b1508d2](https://github.com/user-attachments/assets/a00d62e9-9770-4736-b847-a038423ecd84)
