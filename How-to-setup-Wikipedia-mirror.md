# How to setup Wikipedia mirror?


### Prerequesites
* MySQL with phpmyadmin
* Apache
* Java 1.7 or newer

### Steps:

#### 1. Create a database in MySQL

#### 2. Download mediawiki and install it

http://www.mediawiki.org/

#### 3. Download the latest Wikipedia dump

The `XXwiki-latest-pages-articles.xml.bz2` file. Check the dumps download locations: http://en.wikipedia.org/wiki/Wikipedia:Database_download#Where_do_I_get...

#### 4. Download mwdumper.jar

Download location https://integration.wikimedia.org/ci/view/Java/job/MWDumper-package/ For more read: http://www.mediawiki.org/wiki/Manual:MWDumper

#### 5. Run the import

`nohup java -jar mwdumper-1.16.jar --format=sql:1.5 dewiki-20141111-pages-articles.xml.bz2 | mysql -u your_username -pyour_password -D wikipedia_mirror_name > /dev/null 2>&1 &`

... the import can take some time. For small wikipedias about a day, for larger (e.g., English) it can take 1-3 days.

#### 6. Give it a try

Go to http://your-web-server.com/wikipedia_mirror_name/

#### You are done!