# How to create Lucene index

### Prerequesites
* running Wikipedia mirror
* Java 1.7 or newer

### Steps:

#### 1. Download latest LuceneSearch

http://sourceforge.net/projects/lucene-search/files/lucene-search/

#### 2. Unpack it in `/usr/local/search/your-index-dir/`

#### 3. Configure it

`./configure`
Note: If you create English Wikipedia mirror, then its not necessary to do any modifications. For other languages, your should set your language in `lsearch-global.conf`

#### 4. Start building the index

`nohup ./build > build.log 2>&1 & `
... the index creation can take 1-2 days for small Wikipedias. For large Wikipedias (e.g., English) it can take 3-5 days.

#### 5. Start the Lucene index daemon

`nohup ./lsearchd > /dev/null 2>&1 &`
Note: by default the Lucene index will listen on port `8123`. If you want to change it, uncomment and set the following line in `lsearch.conf`

`# Search.port=8000`

#### 6. Test it.

If your Lucene daemon is up and running, give it a try:

`http://example.org:8125/search/wikipedia_mirror_name/Maradona?limit=10`

You are done!