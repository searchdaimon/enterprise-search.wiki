# Test data

Searchdaimon have collected some data set useful for testing. More information is available at: http://www.opentestsearch.com/test-sets/

We recommend that you set up at least 2 different collection with data. For example by indexing the following with the Intranet connector:

<pre>
Collection name    Url
Enwiki             http://datasets.opentestset.com/datasets/enwiki_2011/basic/
Enronsmall         http://datasets.opentestset.com/datasets/Enron_files/basic/lay-k/
</pre>

You may want to set the "delay" option to 0 when you add you collection so the crawler gos as fast as possible.

# Using attack.pl - batch runing querys

The attack.pl is a script for running a list of queries on the ES. It is normally used before and after a change to see what impact the change had on search results. It takes a host name and a file with queries.

Some queries that match the test collection are available in the meta/testqueries.txt file ( More information about why we use some of this queries is available at http://www.opentestsearch.com/example-queries/ ). 

**For example:**  
`perl perl/attack.pl localhost meta/testqueries.txt`

This will use each line in the meta/testqueries.txt as a query, and do a search on the localhost for thus queries. The output will look something like this:

<pre>
-----------------------------------------------------------------------
| Query                                    | Time    | Hits      | T  |
-----------------------------------------------------------------------
| "to be or not to be"                     | 0.12568 |         0 |  0 |
| desert sky report                        | 0.34322 |        41 |  0 |
| Doug Birdsall party                      | 0.12558 |         0 |  0 |
| gas base contract                        | 0.30690 |       112 |  0 |
| "State and local officials"              | 0.12390 |         0 |  0 |
</pre> 

