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

### Setup own Wikipedia mirror and Lucene index (optional)

Having Wikipedia mirror and/or Lucene index is optional. However, for more efficient entity linking we recommend to run own Wikipedia mirror and Lucene index. Learn [how to setup own Wikipedia mirror](https://github.com/entityclassifier-eu/entityclassifier-rest/wiki/How-to-setup-Wikipedia-mirror) and [how to create a Lucene index](https://github.com/entityclassifier-eu/entityclassifier-rest/wiki/How-to-create-Lucene-index).

Note: even without own Wikipedia mirror and Lucene index you can use Entityclassifier.eu; by consuming the live Wikipedia mirror API.

### Run the configurator

