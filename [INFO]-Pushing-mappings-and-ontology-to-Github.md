The Mappings UI can be configured to push to a Github repository the updated ontology and mappings files. The needed configuration is now detailed. Note that **only master branch** of repositories is supported.

## Indicating what to run

The main server can run the interface server, the github ontology updater, the mappings files github updater, or any combination of them. To indicate which of them should be running, the following parameters in config.js file have to be changed:


* **run.server** = boolean, to indicate if interface web server should run.
* **run.githubUpdater.mappings** = boolean, to indicate if process to push mappings to github should run.
* **run.githubUpdater.ontology** = boolean, to indicate if proccess to push ontology to github should run.

## Github configuration

Whether you decide to run the mapping updater, the ontology updater, or both, some details about your github account and the repository have to be filled.

* **repositoryFolder** = Absolute path. Indicates where the local copy of the repository should be stored.
* **repositoryMappingsFolder** = Relative path inside the repository folder where the mappings should be stored.
* **repositoryOntologyFolder** = Relative path inside the repository folder where the ontology should be stored.
* **updateFrequencyMinutes** = Update frequency in minutes. Indicates how ofter the ontology and mappings are pushed if there has been any change.

In addition, you need to set two environment variables, either using a .env file in the root of the project (recommended), or in the traditional way. Those variables are:
* **GITHUB_USERNAME** = username of Github account used to push files.
* **GITHUB_PASSWORD** = password of Github account used to push files.
* **GITHUB_NAME**= complete name of Github account used to push files.
* **GITHUB_EMAIL**= email of Github account used to push files.
* **GITHUB_REPOSITORY**= the https URL of the github repository you want to push to in production mode.
* **GITHUB_REPOSITORY_DEV**= he https URL of the github repository you want to push to in development mode.

## Mappings pushing configuration

There is no extra configuration to run the mappings push process.

## Ontology pushing configuration

The most important thing is to use an instance of a modified version of WebProtege 3.0. This version allows to query for the last version of the ontology among other features, so a regular version will not work.
The modified version is https://github.com/ismaro3/webprotege

The configuration parameters that you have to change are:


* **projectID** = The ID of the project to extract the ontology from.
* **ontologyFileBaseName** = The name of the pushed ontology files, without the extension.
* **ontologyFormats** = The formats that will be extracted and pushed.

In addition, you need to set two environment variables, either using a .env file in the root of the project (recommended), or in the traditional way. Those variables are:
* **MONGODB_WEBPROTEGE_URI** = Complete URI of Webprotege MongoDB database.
* **WEBPROTEGE_URL** = The URL where the WebProtege instance is running.
