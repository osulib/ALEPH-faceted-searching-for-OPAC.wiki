# FACET SEARCHING FOR ALEPH OPAC

## Requirements:
ALEPH version 21 (for below purposed procession of years of publishing, otherwise ver. 18); ALEPH X-server, Perl with implemented modules: XML::XPath (this one might not be included in Perl ALEPH distribution), DBI, LWP, POSIX, 
JavaScript, AJAX, CGI.

## Description 
Front-end process: On OPAC short-results web page a search set No. and amount of recs. found are determined from OPAC placeholders. These values are processed by JavaScript class facets, which code is mostly in standalone file facets.js. This class uses AJAX call to cgi script `facets.cgi`, which is simple csh redirection to outside of Apache dirs located Perl script `facets.pl`. This Perl script calls X-server function (op) “present” to get set of record Nos. of the current search set. Then, Oracle z01 and z02 tables are queried to get facets as acc headings for these records. The results are processed and returned back to end user JavaScript as xml response, which is again processed and displayed. The recently performed facet filter name is now marked bold and a new link “Cancel filters” is added to beginning of facet html element. The Perl script also stores temporary results of these X-server and Oracle queries for faster responding when listing through results on more www pages.

The facets as to their type and contents can be defined fully upon admin decision. The amount of facets values for each type can be limited to total amount of displayed recommendations, as well as to amount of primarily displayed with link “show more” to display others. The procession can be defined for more OPAC language versions. Sorting of facet values in each group can be set as: by no. of corresponding recs descending and by alphabet ascending or descending.

**Creator**: Matyas Franciszek Bajger ( http://bajger.wz.cz, matyas.bajger@seznam.cz ), University of Ostrava Library (http://library.osu.eu) , 2016-2017.
**Licence**: GNU GPL version 3.0
**Live example**: [http://aleph.osu.cz](http://aleph.osu.cz) (University of Ostrava Library)
 
