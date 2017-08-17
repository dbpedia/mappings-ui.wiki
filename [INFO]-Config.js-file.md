The `config.js` file contains important configuration of the Mappings UI. Here, there is a description of the fields that have to be filled, excluding those that are configured using environment variables.

| config variable         | mandatory | description |
|:------------------------------ |:-------- |:-------- |
| tempDirectory | YES |  Directory of system used to store temporary files.  |
| run.server |  YES | Whether to run the web server or not.  |
| run.githubUpdater.mappings | YES |  Whether to sync mappings with github repository or not.  |
| run.githubUpdater.ontology | YES |  Whether to push ontology from webprotege to github repository or not.  |
| baseUrl |  YES | URL where the system will be running.  |
| authAttempts.forIp |YES |   How many failed auth attempts to block an IP address.  |
| authAttempts.forIpAndUserYES |  |  How many failed auth attempts to block an IP with same user.  |
| posts.charLimit | YES |  Limit of characters of a help post.  |
| mappings.charLimit | YES | Limit of characters of a mapping. |
| mappings.statsUpdateFrequencyMinutes |YES |  How often, in minutes, mappings stats will be updated from Extraction Framework. |
| github.repositoryFolder | Only if github sync | Folder where github repository local copy will be stored. |
| github.repositoryMappingsFolder | Only if github sync | Folder inside github repository that contains mappings. |
| github.repositoryOntologyFolder |Only if github sync |  Folder inside github repository that contains ontology files. |
| github.updateFrequencyMinutes |Only if github sync |  How often, in minutes, github mappings sync and ontology push are performed. |
| webProtegeIntegration.projectID | Only if WP integration | ID of WebProtege project the ontology is obtained from. |
| webProtegeIntegration.ontologyFileBaseName | Only if WP integration | Name of ontology file to be pushed to repository, without extension.|
| webProtegeIntegration.ontologyFormats |Only if WP integration |  Formats, separated by comma, the ontology will be exported. Possible formats are owx,owl,ttl,omx,ofn. |
| nodemailer.host | Only if mail | SMTP host of email |
| nodemailer.port |Only if mail |  SMTP port of email |
| nodemailer.secure |Only if mail |  Whether SMTP server uses security |