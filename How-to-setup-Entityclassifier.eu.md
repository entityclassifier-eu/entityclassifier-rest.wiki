# How to setup Entityclassifier.eu?

## Downloading and running the system

### Prerequesites
* Java 1.7 or newer
* [mongoDB v2.4.3](http://docs.mongodb.org/manual/installation/) or newer
* [Redis v2.6.16](http://redis.io/download) or newer
* (optional) Wikipedia mirror for a language
* (optional) Lucene index for a language
* (optional) Surface Form Index endpoint for a language

### Clone the repository

`git clone -b master https://github.com/entityclassifier-eu/entityclassifier-rest.git`

### (optional) Setup own Wikipedia mirror and Lucene index

Having Wikipedia mirror and/or Lucene index is optional. However, for more efficient entity linking we recommend to run own Wikipedia mirror and Lucene index. Learn [how to setup own Wikipedia mirror](https://github.com/entityclassifier-eu/entityclassifier-rest/wiki/How-to-setup-Wikipedia-mirror) and [how to create a Lucene index](https://github.com/entityclassifier-eu/entityclassifier-rest/wiki/How-to-create-Lucene-index).

Note: even without own Wikipedia mirror and Lucene index you can use Entityclassifier.eu, by consuming the live Wikipedia's API.

### Run the build script

In the install folder there is a build script. Before running the script double-check the following checklist:

- **Write down the Lucene endpoint URL** (for each language). You will be asked for it while executing the build script. Note: it is optional to have a Lucene index. Due performance issues we recommend having one. It is used for entity linking.

- **Write down the URL of the running Wikipedia mirrors** (for each language). You will be asked for it while executing the build script. Note. it is optional, but we recommend having one. It is used for entity linking.

- **Write down the port of the running Redis instance.** You will be asked for it while executing the build script.


After you double-checked the checklist you can run the build script:

`bash build.sh`

The script will download all required datasets and prepare the configuration document.

### Load the datasets in your mongoDB data store

Instructions on [how to load the datasets](https://github.com/entityclassifier-eu/entityclassifier-rest/wiki/How-to-setup-Wikipedia-mirror).

Prerequisites:
- installed and running mongoDB instance


### Deploy the REST API

### In a stand-alone Glassfish instance

Compile the `entityclassifier-rest` application and deploy the war to your Glassfish instance.

### Test it

`curl -v "http://localhost:8080/thd/api/v2/extraction?apikey=YOUR_API_KEY&format=xml&provenance=thd&entity_type=ne" -d "The Charles Bridge is a famous historic bridge that crosses the Vltava river in Prague, Czech Republic."`

You are done!







