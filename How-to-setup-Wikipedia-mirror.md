# How to setup Wikipedia mirror


### Prerequesites
* MySQL with phpmyadmin
* Apache
* Java 7 or newer

### Steps:
1. Create database in MySQL.
2. Download mediawiki and install it. http://www.mediawiki.org/
3. Download the latest Wikipedia dump (XXwiki-latest-pages-articles.xml.bz2 file). Check the dumps download locations: http://en.wikipedia.org/wiki/Wikipedia:Database_download#Where_do_I_get...
4. Download mwdumper.jar from https://integration.wikimedia.org/ci/view/Java/job/MWDumper-package/ For more read: http://www.mediawiki.org/wiki/Manual:MWDumper
5. Run the import

`java -jar mwdumper-1.16.jar --format=sql:1.5 pages_full.xml.bz2 | mysql -u your_username -p your_password -D wiki_mirror_name `