# How to load the datasets

### Prerequisites
* Installed and running mongoDB instance 
* Java 1.7 or newer

### Steps:

#### 1. Clone this repository and build the tool

`git clone -b master https://github.com/entityclassifier-eu/data-loader.git`

#### 2. Download all the datasets as listed above.

Download the datasets. The list of required datasets are as follows:
  * [English](http://boa.lmcloud.vse.cz/LHD/3.9/en.LHDv1.draft.nt.gz), [German](http://boa.lmcloud.vse.cz/LHD/3.9/de.LHDv1.draft.nt.gz) and [Dutch](http://boa.lmcloud.vse.cz/LHD/3.9/nl.LHDv1.draft.nt.gz) LHD v1.0 datasets
  * DBpedia instances datasets for [English](http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/en/instance_types_en.nt.bz2), [German](http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/de/instance_types_de.nt.bz2) and [Dutch](http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/nl/instance_types_nl.nt.bz2)
  * DBpedia interlanguage links datasets for [English](http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/en/interlanguage_links_en.ttl.bz2), [German](http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/de/interlanguage_links_de.ttl.bz2) and [Dutch](http://data.dws.informatik.uni-mannheim.de/dbpedia/2014/nl/interlanguage_links_nl.ttl.bz2)
  * YAGO2S datasets: [YAGO labels](http://resources.mpi-inf.mpg.de/yago-naga/yago/download/yago/yagoLabels.tsv.7z), [YAGO types](http://resources.mpi-inf.mpg.de/yago-naga/yago/download/yago/yagoTypes.tsv.7z)

#### 3. Prepare the configuration file

The configuration file contains locations to each required dataset. The configuration file is a Java property file. See the configuration file [example](https://github.com/entityclassifier-eu/data-loader/blob/master/src/main/resources/resources/settings.ini) bellow.

`enDbpediaInstances=/home/milan/data/instance_types_en.nt`
`deDbpediaInstances=/home/milan/data/instance_types_de.nt`
`nlDbpediaInstances=/home/milan/data/instance_types_nl.nt`

`enLHD10=/home/milan/data/en.LHDv1.draft.nt`
`deLHD10=/home/milan/data/de.LHDv1.draft.nt`
`nlLHD10=/home/milan/data/nl.LHDv1.draft.nt`

`interlangLinksEN=/home/milan/data/interlanguage_links_en.ttl`
`interlangLinksDE=/home/milan/data/interlanguage_links_de.ttl`
`interlangLinksNL=/home/milan/data/interlanguage_links_nl.ttl`

`yagoLabels=/home/milan/data/yagoLabels.tsv`
`yagoTypes=/home/milan/data/yagoTypes.tsv`

#### 4. Run the datasets loader
Get the latest version of loader https://raw.githubusercontent.com/entityclassifier-eu/data-loader/master/target/data-loader-1.0-SNAPSHOT-jar-with-dependencies.jar

Run the loader

`java -Xms9G -Xmx9G -XX:MaxPermSize=1G -XX:PermSize=512M -jar data-loader-1.0-SNAPSHOT.jar /home/milan/data/settings.ini all thddb`

You can run the loader once which will import all the datasets or you can individually import each dataset. For this see the description of the second parameter.

Following parameters are implemented:
* param(1): settings location - `/home/milan/data/settings.ini` in the example above
* param(2): dataset to load (all - will load all dataset, one by one) - `all` in the example above

Other possible values: `loadDbpediaInstanceTypesEN`, `loadDbpediaInstanceTypesDE`, `loadDbpediaInstanceTypesNL`, `loadInterlanguageLinksEN`, `loadInterlanguageLinksDE`, `loadInterlanguageLinksNL`, `loadYAGOLabels`, `loadYAGOTypes`, `loadLHD10EN`, `loadLHD10DE`, `loadLHD10NL`

* param(3): mongodb database name - `thddb` in the example above

Important note: the dataset import can take some time. Approximately 1-2 days for the three languages (en, de, nl).

#### 5. Create indexes

Create the following indexes using the mongoDB shell

LHD related indexes:
* `db.en_entities_thd_lhd10.createIndex({uri: 1})`
* `db.en_entities_thd_lhd10.createIndex({label: 1})`
* `db.de_entities_thd_lhd10.createIndex({uri: 1})`
* `db.de_entities_thd_lhd10.createIndex({label: 1})`
* `db.nl_entities_thd_lhd10.createIndex({uri: 1})`
* `db.nl_entities_thd_lhd10.createIndex({label: 1})`

DBpedia related indexes:
* `db.en_entities_dbpedia.createIndex({uri: 1})`
* `db.en_entities_dbpedia.createIndex({label: 1})`
* `db.de_entities_dbpedia.createIndex({uri: 1})`
* `db.de_entities_dbpedia.createIndex({label: 1})`
* `db.nl_entities_dbpedia.createIndex({uri: 1})`
* `db.nl_entities_dbpedia.createIndex({label: 1})`
* `db.interlanguage_links.createIndex({en_uri: 1})`
* `db.interlanguage_links.createIndex({de_uri: 1})`
* `db.interlanguage_links.createIndex({nl_uri: 1})`

YAGO related indexes:
* `db.entities_yago.createIndex({uri: 1})`
* `db.entities_yago.createIndex({label: 1})`
* `db.entities_yago.createIndex({"labels.lang": 1})`

#### 6. Test it.

In the mongodb shell, using the commands `db.getCollectionNames()` and `db.collection_name.getIndexes()` check whether you have the required collections and indexes in your database.

##You are done!