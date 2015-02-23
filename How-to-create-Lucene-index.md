# How to create Lucene index

### Prerequesites
* running Wikipedia mirror
* Java 7 or newer

### Steps:
1. Download latest LuceneSearch: http://sourceforge.net/projects/lucene-search/files/lucene-search/
2. Unpack it in /usr/local/search/your-index-dir/
3. Configure it. Run `./configure` If you create English Wikipedia mirror, then its not necessary to do any modifications. For other languages, your should set your language in `lsearch-global.conf`

`nohup java -jar mwdumper-1.16.jar --format=sql:1.5 dewiki-20141111-pages-articles.xml.bz2 | mysql -u your_username -pyour_password -D de_wikipediamirror_2014 > /dev/null 2>&1 &`

... the import can take some time. For small wikipedias about a day, for larger (e.g., English) it can take 1-3 days.

After the import is done, your Wikipedia mirror should be up and running!