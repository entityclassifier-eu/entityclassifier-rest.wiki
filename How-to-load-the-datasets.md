# How to load the datasets

### Prerequisites
* Installed and running mongoDB instance 
* Datasets downloaded. The list of required datasets are as follows:
  * English, German and Dutch partition of LHD v1.0
  * DBpedia instances partitions for English, German and Dutch
  * DBpedia interlanguage links for English, German and Dutch
  * YAGO2S partitions (YAGO labels, YAGO types, YAGO multilanguage labels, yago taxonomy?)

### Steps:

#### 1. Clone this repository and build the tool

#### 2. Download all the datasets as listed above.

Copy the datasets in the same location where is the compiled jar of the tool.

#### 3. Prepare the configuration file

The configuration file contains locations to each required dataset. The configuration file is a Java property file. See the example of a configuration file bellow.

`enDbpediaInstances=/home/milan/datasets/instance_types_en.nt`
`deDbpediaInstances=/home/milan/datasets/instance_types_de.nt`
`nlDbpediaInstances=/home/milan/datasets/instance_types_nl.nt`

`enLHD10=/home/milan/datasets/en.LHDv1.draft.nt`
`deLHD10=/home/milan/datasets/de.LHDv1.draft.nt`
`nlLHD10=/home/milan/datasets/nl.LHDv1.draft.nt`

`interlangLinksEN=/home/milan/datasets/interlanguage_links_en.ttl`
`interlangLinksDE=/home/milan/datasets/interlanguage_links_de.ttl`
`interlangLinksNL=/home/milan/datasets/interlanguage_links_nl.ttl`

`yagoLabels=/home/milan/datasets/yagoLabels.tsv`
`yagoTypes=/home/milan/datasets/yagoTypes.tsv`
`yagoMultilanguageLabels=/home/milan/datasets/yagoMultilingualInstanceLabels.tsv`
`yagoTaxonomy=/home/milan/datasets/yagoTaxonomy.tsv`

#### 4. Run the datasets loader

TODO

#### 5. Create needed indexes

Create the following indexes using the mongoDB shell

LHD related indexes:
* db.en_entities_thd_lhd10.createIndex({uri: 1})
* db.en_entities_thd_lhd10.createIndex({label: 1})
* db.de_entities_thd_lhd10.createIndex({uri: 1})
* db.de_entities_thd_lhd10.createIndex({label: 1})
* db.nl_entities_thd_lhd10.createIndex({uri: 1})
* db.nl_entities_thd_lhd10.createIndex({label: 1})

DBpedia related indexes:
* db.en_entities_dbpedia.createIndex({uri: 1})
* db.en_entities_dbpedia.createIndex({label: 1})
* db.de_entities_dbpedia.createIndex({uri: 1})
* db.de_entities_dbpedia.createIndex({label: 1})
* db.nl_entities_dbpedia.createIndex({uri: 1})
* db.nl_entities_dbpedia.createIndex({label: 1})
* db.interlanguage_links.createIndex({en_uri: 1})
* db.interlanguage_links.createIndex({de_uri: 1})
* db.interlanguage_links.createIndex({nl_uri: 1})

YAGO related indexes:
* db.entities_yago.createIndex({uri: 1})
* db.entities_yago.createIndex({label: 1})
* db.entities_yago.createIndex({"labels.lang": 1})

#### 6. Test it.

Using the commands `db.getCollectionNames()` and `db.collection_name.getIndexes()` check whether you have the required collections and indexes in your database.

You are done!