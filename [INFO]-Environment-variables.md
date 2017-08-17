Some secrets are stored in environment variables. To make configuration easier, a `.env` file is also supported. Here, the possible environment variables are described:


| variable                         | mandatory | description |
|:------------------------------ |:-------- |:-------- |
| SMTP_ADDRESS | If mail     | Mail address used to send mails in name of the system.     |
| SMTP_NAME | If mail     | Name shown while sending mails in name of the system.     |
| SMTP_PASSWORD | If mail     | Plain text password of such mail account.     |
| COOKIE_SECRET |   YES   | Secret key to encrypt cookies.     |
| GITHUB_USERNAME | If github sync   | Username of github account that will push mappings and/or ontology.    |
| GITHUB_PASSWORD | If github sync      | Password of github account that will push mappings and/or ontology.    |
| GITHUB_NAME | If github sync    | Complete name of github account that will push mappings and/or ontology.    |
| GITHUB_EMAIL | If github sync     | Email of github account that will push mappings and/or ontology.    |
| GITHUB_REPOSITORY | If github sync    | Github repository  mappings and/or ontology should be synced with.   |
| GITHUB_REPOSITORY_DEV | If github sync     | Github repository  mappings and/or ontology should be synced with. Development mode   |
| EXTRACTION_FRAMEWORK_URL |  YES    | URL where Extraction Framework instance is running  |
| MONGODB_URI |  YES    | `mongodb://` URI of the MongoDB database to use.  |
| MONGODB_URI_DEV |  YES    | `mongodb://` URI of the MongoDB database to use. Development mode  |
| MONGODB_WEBPROTEGE_URI |  If WebProtege ontology push    | `mongodb://` URI of the Webprotege MongoDB database.  |
| WEBPROTEGE_URL |  If WebProtege ontology push    | HTTP url of the Webprotege instance.  |

