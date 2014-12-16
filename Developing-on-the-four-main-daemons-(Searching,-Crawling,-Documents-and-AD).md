![Aub article](https://raw.github.com/searchdaimon/enterprise-search/5f10395764f68eb3d69c8bd6d8d600f44287977e/doc/images/40px-Splitsection.png) **This article is a work in progress. You can help Searchdaimon by expanding it with information you know.**

The ES has four main daemons that handle different tasks. They are all located in the bin folder, and are commonly run from the command line when doing development.

1. **searchdbb** - Do the actual searching. Get the queries to search for from cgi-bin/dispatcher_allbb.
2. **crawlManager2** - Get told what to crawl and add the data to the index. Also handle lookups of security information in 3-party system.
3. **boitho-bbdn** - Get crawled documents from crawlManager2 and extract the text, makes thumbnails and add them to the repository. Another program will be told to index the repository later.
4. **boithoad** - Dedicated daemon for talking to Active Directory. The code will be a plugin for crawlManager2 some day.

### Running the daemons manually from the command line

When developing on the ES core you may want to run one or more of the main daemons from the command line to see what debug information they produce. Running from the command line is also necessarily when using debugging tools like [GDB](http://en.wikipedia.org/wiki/GNU_Debugger) and [Valgrind](http://en.wikipedia.org/wiki/Valgrind).

Most of the debug information is outputted through a login library. It can either be discarded (the default), redirected to a file or printed on the console.
To get the debug info printed on the console you have to set the environment flags BBLOGGER_APPENDERS to 1 and set the severity level BBLOGGER_SEVERITY.


#### Stop the existing instance from the admin panel
Before you can run a daemon from the command line the already running instance must be stopped. Access the web admin panel, and under "Manage services" stop the ones you are planning to run manually.

#### From where
You must login to the ES with ssh, su to the boitho user and enter the /home/boitho/boithoTools folder before you can run any of the daemons.

Typically you login as root and:  
<pre>
su – boitho
cd boithoTools
</pre>

##### Example running searchdbb:
`env BBLOGGER_APPENDERS=1 BBLOGGER_SEVERITY=5 bin/searchdbb`

# The search kernel - searchdbb
Do the actual searching. Get the queries to search for from cgi-bin/dispatcher_allbb.

### Running
`env BBLOGGER_APPENDERS=1 BBLOGGER_SEVERITY=5 bin/searchdbb`

The searchdbb daemon also have some command line option you should enable when running from the command line:

* -f <b>F</b>ast startup. Skip thesaurus rebuild and index pre-chasing  
* -s <b>S</b>ingle process. Will not create a new process for each query nor use multiple threads

Example:

`env BBLOGGER_APPENDERS=1 BBLOGGER_SEVERITY=5 bin/searchdbb -f -s`

Now you can go to the search interface and search for something. Observe how the searchdbb daemon outputs debug info to the ssh console.

##### Valgrind
Sometimes you may want to run [Valgrind](http://valgrind.org/) to look for memory leeks and errors.

Example:

`env BBLOGGER_APPENDERS=1 BBLOGGER_SEVERITY=5 valgrind --leak-check=full --max-stackframe=5247212 bin/searchdbb -f -s`

### Command line arguments
The search kernel supports some command line arguments that may be useful when running it manually.

<table border="0">
  <tr>
    <td>Argument&nbsp;&nbsp;&nbsp;</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td><b>-m</b>&nbsp;<i>number</i></td>
    <td><b>M</b>ax. The search kernel will exit after max <i>number</i> of queries. Normally <b>-m</b> are used with <b>-s</b> or <b>-t</b> to run a certain number and queries and then exit so valgrind can do a full memory leek check</td>
  </tr>
  <tr>
    <td><b>-l</b></td>
    <td><b>L</b>og. Log messages to the logs/searchd.log file</td>
  </tr>
  <tr>
    <td><b>-o</b></td>
    <td>Pre<b>o</b>pen. Open up index files before starting</td>
  </tr>
  <tr>
    <td><b>-b</b> <i>file</i></td>
    <td><b>B</b>rank file. Load static rank information from brank <i>file</i></td>
  </tr>
  <tr>
    <td><b>-s</b></td>
    <td><b>S</b>ingle. Do not fork for new connections nor use multiple threads</td>
  </tr>
  <tr>
    <td><b>-t</b></td>
    <td>Single with <b>T</b>hreads. Do not fork for new connections but will use multiple threads</td>
  </tr>
  <tr>
    <td><b>-f</b></td>
    <td><b>F</b>ast startup. Skip time consuming task at startup so we can start to answer queries faster. Often used when running the searchdbb from the commandline and we don't want to wait for spelling etc</td>
  </tr>
  <tr>
    <td><b>-c</b></td>
    <td>No <b>c</b>ache. Do not cache indexes</td>
  </tr>
  <tr>
    <td><b>-A</b>&nbsp;<i>number</i></td>
    <td>Set <b>a</b>ppenders</td>
  </tr>
  <tr>
    <td><b>-L</b>&nbsp;<i>number</i></td>
    <td>Set <b>l</b>og severity</td>
  </tr>
  <tr>
    <td><b>-S</b>&nbsp;<i>number</i></td>
    <td>Set <b>s</b>pelling min freq</td>
  </tr>
  <tr>
    <td><b>-a</b>&nbsp;<i>seconds</i></td>
    <td><b>A</b>larm. Set how long a query can run for. Default is 60 seconds. When the time is up the searchdbb will receive and alarm and exit the process that was running the query</td>
  </tr>
</table>


# Crawler and user systems - crawlManager2 
Get told what to crawl and add the data to the index. Also handle lookups of security information in 3-party system.

### Running

`env BBLOGGER_APPENDERS=1 BBLOGGER_SEVERITY=5 bin/crawlManager2`

### Command line arguments
The crawler manager supports some command line arguments that may be useful when running it manually.

<table border="0">
  <tr>
    <td>Argument&nbsp;&nbsp;&nbsp;</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td><b>-m</b>&nbsp;<i>number</i></td>
    <td><b>M</b>ax. Exit after max <i>number</i> of queries. Normally <b>-m</b> are used with <b>-s</b> to run a certain number and crawls and then exit so valgrind can do a full memory leek check</td>
  </tr>
  <tr>
    <td><b>-s</b></td>
    <td><b>S</b>ingle. Do not fork for new connections nor use multiple threads</td>
  </tr>
</table>


# Document manager - boitho-bbdn
Get crawled documents from crawlManager2 and extract the text, makes thumbnails and add them to the repository. Another program will be told to index the repository later.

### Plugins

The document manager uses plugins to extract the text from the files is gets. Please see the main article for more information about them: [[Plugin: File filter]]

### Running from the command line

`env BBLOGGER_APPENDERS=1 BBLOGGER_SEVERITY=5 bin/boitho-bbdn`

### Command line arguments
The crawler manager supports some command line arguments that may be useful when running it manually.

<table border="0">
  <tr>
    <td>Argument&nbsp;&nbsp;&nbsp;</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td><b>-m</b>&nbsp;<i>number</i></td>
    <td><b>M</b>ax. Exit after max <i>number</i> of queries. Normally <b>-m</b> are used with <b>-s</b> to run a certain number and crawls and then exit so valgrind can do a full memory leek check</td>
  </tr>
  <tr>
    <td><b>-s</b></td>
    <td><b>S</b>ingle. Do not fork for new connections nor use multiple threads</td>
  </tr>
</table>


# Active Directory integration - boithoad 
Dedicated daemon for talking to Active Directory. The code will be a plugin for crawlManager2 some day.

### Running

`env BBLOGGER_APPENDERS=1 BBLOGGER_SEVERITY=5 bin/boithoad `