The ES has four main daemons that handle different tasks. They are all located in the bin folder, and are commonly run from the command line when doing development.

1. **searchdbb** - Do the actual searching. Get the queries to search for from cgi-bin/dispatcher_allbb.
2. **crawlManager2** - Get told what to crawl and add the data to the index. Also handle lookups of security information in 3-party system.
3. **boitho-bbdn** - Get crawled documents from crawlManager2 and extract the text, makes thumbnails and add them to the repository. Another program will be told to index the repository later.
4. **boithoad** - Dedicated daemon for talking to Active Directory. The code will be a plugin for crawlManager2 some day.

### Running the daemons manually from the command line

When developing on the ES core you may want to run one or more of the main daemons from the command line to see what debug information they produce. Running from the command line is also necessarily when using debugging tools like [GDB](http://en.wikipedia.org/wiki/GNU_Debugger) and [Valgrind](http://en.wikipedia.org/wiki/Valgrind).

Most of the debug information is outputted thru a login library. It can either be discarded (the default), redirected to a file or printed on the console.
To get the debug info printed on the console you have to set the environment flags BBLOGGER_APPENDERS to 1 and set the severity level BBLOGGER_SEVERITY.


#### Stopp the existing instance
Before you can run a daemon from the command line the already running instance must be stopped. Access the web admin panel, and under "Manage services" stop the ones you are planning to run manually.

#### Running
You must login to the ES with ssh, su to the boitho user and enter the /home/boitho/boithoTools folder before you can run any of the daemons.

Typically you login as root and:  
<pre>
su – boitho
cd boithoTools
</pre>

##### Example running searchdbb:

`env BBLOGGER_APPENDERS=1 BBLOGGER_SEVERITY=5 bin/searchdbb`

The searchdbb daemon also have some command line option you should enable when running from the command line:

* -f **F**ast startup. Skip thesaurus rebuild and index pre-chasing  
* -s **S**ingle process. Will not create a new process for each query

Example:

`env BBLOGGER_APPENDERS=1 BBLOGGER_SEVERITY=5 bin/searchdbb -f -s`

Now you can go to the search interface and search for something. Observe how the searchdbb daemon outputs debug info to the ssh console.