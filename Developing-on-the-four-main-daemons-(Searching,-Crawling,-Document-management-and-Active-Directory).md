The ES has four main daemons that handle different tasks. They are all located in the bin folder, and are commonly run from the command line when doing development.

1. **searchdbb** - Do the actual searching. Get the queries to search for from cgi-bin/dispatcher_allbb.
2. **crawlManager2** - Get told what to crawl and add the data to the index. Also lookup security information from 3-pary system.
3. **boitho-bbdn** - Get crawled documents from crawlManager2 and extract the text, makes thumbnails and add them to the repository. Another program will be told to index the repository later.
4. **boithoad** - Dedicated daemon for talking to Active Directory. The code will be a plugin for crawlManager2 on day.

### Running the daemons manually from the command line

#### Stopp existing instance
First the already running daemon must be stopped. Access the web admin panel. Under "Manage services" stop the ones you are planning to run manually.

#### Running
You must access the ES with ssh, su to the boitho user and enter the /home/boitho/boithoTools folder befor you can run one of the daemons.

Typically you login as root and:  
<pre>
su – boitho
cd boithoTools
</pre>

Example running searchdbb:

`env BBLOGGER_APPENDERS=1 BBLOGGER_SEVERITY=5 bin/searchdbb`

The searchdbb daemon also have some command line option you should enable when running from the command line:

* -f **F**ast startup. Skip thesaurus rebuild and index pre-chasing  
* -s **S**ingle process. Will not create a new process for each query

Example:

`env BBLOGGER_APPENDERS=1 BBLOGGER_SEVERITY=5 bin/searchdbb -f -s`

Now you can go to the search interface and search for something. Observe how the searchdbb daemon outputs debug info to the ssh console.