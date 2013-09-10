![Aub article](https://raw.github.com/searchdaimon/enterprise-search/5f10395764f68eb3d69c8bd6d8d600f44287977e/doc/images/40px-Splitsection.png) **This article is a work in progress. You can help Searchdaimon by expanding it with information you know.**

#Tools for interact with documents
The ES utilizes a system where 5000 documents are grouped together and stored in a type of "bucket" we call a "lot".

To interact with document there is two basic tools; **rreadbb** for printing all documents and **PageInfobb** for getting extended information about a single document.

## rreadbb – Print information on all documents in a lot.
The rreadbb tool prints out information on the documents in a lot.

Example:  
Print information about lot 1 in the Enronsmall collection.  
`bin/rreadbb 1 Enronsmall`  

You can also use 0 as lot number to get all the lots in a collection.

### Command line arguments

<table border="0">
  <tr>
    <td>Argument&nbsp;&nbsp;&nbsp;</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td><b>-h</b></td>
    <td><b>H</b>tml. Print the content of the document</td>
  </tr>
  <tr>
    <td><b>-a</b></td>
    <td><b>A</b>cl. Print any Access control associated with the document.</td>
  </tr>
  <tr>
    <td><b>-s</b></td>
    <td><b>S</b>tatistics. Print statistics about the lot</td>
  </tr>
  <tr>
    <td><b>-r</b></td>
    <td><b>R</b>eponame. Use an alternative repository name</td>
  </tr>
</table>


## PageInfobb - Print information about a single document

Example:  
Prints information about document with the document id 481 in the Enronsmall collection.  
`bin/PageInfobb 481 Enronsmall`  


### Command line arguments

<table border="0">
  <tr>
    <td>Argument&nbsp;&nbsp;&nbsp;</td>
    <td>&nbsp;</td>
  </tr>
  <tr>
    <td><b>-h</b></td>
    <td><b>H</b>tml. Print the content of the document</td>
  </tr>
  <tr>
    <td><b>-s</b></td>
    <td><b>S</b>ummary. Print the text summary if we have it</td>
  </tr>

  <tr>
    <td><b>-w</b></td>
    <td><b>W</b>ords. Print all the words in the document</td>
  </tr>
</table>
_Other options may also be available, pleas see the source code for more info_