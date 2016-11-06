Here is a brief description of the REST API endpoints, which is a copy of the RAML documents, available at the root of the repo.

current version: 0.1

# Articles

## /api/0.1/articles/
Properties:
* **id**: number (provided when reading from the server or to provide when reading/updating/deleting)
* **url**: string (url of the web page, provided when reading from the server, not modifiable)
* **title**: string (optional at creation, not at update time)
* **descriptionText**: string (optional)
* **authorUserIds**: array of AuthorUser (optional)
* **isDraft**: boolean (optional)
* **isPublic**: boolean (optional), whether everyone (even disconnected) can see the article
* **descriptionMedia**: a Picture (optional) to describe the article

# Pictures

Properties:
* **id**: number (provided when reading from the server or to provide when reading/updating/deleting)
* **title**: string
* **smallUrl**: string
* **mediumUrl**: string
* **bigUrl**: string

# AuthorUser

Usually presented as an object (e.g. {"1" : "writer"} for user 1 is writer of an article)
Properties:
* **id**: number (provided when reading from the server or to provide when reading/updating/deleting)
* **role**: string (one of 'reader', 'writer', 'owner')