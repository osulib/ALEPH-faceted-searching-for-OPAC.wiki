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
 ![scrrenshot live example](aleph.osu.cz/facets/pack/aleph_facets_live_screenshot.jpg)  


# Implementation
## I. Definition of facets

###I.0 Implementation files / pack
The following files – script, configuration, etc. are used in this extension.   
`audience-abbrev-cze.fix` – fix_doc_do_file_08 ALEPH fix for changing Marc21 008 field / 22 position – target   audience code to natural language, Czech version  
`audience-abbrev-eng.fix` – the same, English version  
`close2.png` – image with cross (X) used for hiding html element with facets   
`facets.cgi` – cgi script called by AJAX from OPAC (executable – chmod +x)   
`facets.js` – javascript included in OPAC web pages   
`facets.pl` – Perl script retrieving and processing facets for displaying them (called by the facets.cgi script)   
`genre-abbrev-cze.fix` - fix_doc_do_file_08 ALEPH fix for changing Marc21 008 field / 24-27 and 33 positions (nature of contents and literary form) codes to natural language, Czech version   
`genre-abbrev-eng.fix` – the same, English version   
`osu_facets` – definition of facets used by front-end displaying facets in OPAC, to be stored at $data_tab directory   
`tab_abbrev_LNG_only_cze` – part of $data_tab/tab_abbrev standard ALEPH config. file with translation of Marc21    language codes to natural language. To be added to the $data_tab/tab_abbrev file. Czech version   
`tab_abbrev_LNG_only_eng`  – the same, English version   

_These files are available_ at Github - [https://github.com/osulib/ALEPH-facet-searching-for-OPAC/](https://github.com/osulib/ALEPH-facet-searching-for-OPAC/) or [https://github.com/matyasbajger/](https://github.com/matyasbajger/)
Or a pack with them can be downloaded from [http://aleph.osu.cz/facets/pack/aleph_facets.tgz](http://aleph.osu.cz/facets/pack/aleph_facets.tgz) [2016-02-03]

###I.1 Define facets as common ALEPH ACC headings 
Define facets as common ALEPH ACC headings using common definition tables/files `tab11_acc, tab00.{lng}, tab_expand` located in `$data_tab` of the corresponding BIB base, and potentially further expand procedures. You can also use formerly defined and already used headings, when defined subfields could be omitted for facets from them, or define new headings. It is recommended to name these new headings with starting letter F (like “FLN”, “FYR” etc.) for easier orientation. See below (chapter I.3) for purposed definition of facets. After changing definition of ACC headings, rebuilt this headings using manage-02 and following procedures manage-16, manage-17 and manage-32 (this just if you use z0102 table in definition of logical bases). 

###I.2.  osu_facets configuration file
Take (download) an empty defintion table – file `osu_facets` and save it in `$data_tab` directory of the corresponding BIB base.  
Configure this table. Its syntax is conformable to common ALEPH config. tables. Comments are also lines starting with exclamation mark “!”  

Part I of this file – lines starting with at_sign @ - contain general settings for facets. Namely:  
              BIB base name,   
              Oracle password for this BIB base,   
              Oracle SID (for connection to the database) and  Oracle host DNS,   
              X-server URL (DNS),   
              Max. lines/values of facets in each group that are showed immediately (others can be displayed after clicking on “show more”)  
              Max. lines/values of facets in each group that are displayed in total. If more values are found, they are omitted (trimmed).  
             Language definition for “show more” and “cancel filters” links used in facet html element.  

See heading of this osu_facets table for instructions, how to fill up these values.  

Part II of the file osu_facets contains definition of particular facets and it is used by `facets.pl` Perl script. They are displayed in OPAC in the same order as listed in this file.  
This part is used for referring to ACC headings used for facets (col. 1), selecting or omitting subfields from headings (col. 2), sort order of values (col. 3), and names of facets displayed in OPAC for more languages (col. 4). 
See heading and comments of this osu_facets table for instructions, how to fill up these values.

###I.3 Purposed definition of facets
This is purposed and possible definition of facets for ALEPH BIB base that can be used or modified up to local demands. This setting is based on Marc21 format and AACR2 and RDA cataloguing rules. Language settings are for English and Czech. The facets defined here are (starting with ACC heading code used):

-	AUT authors: taken from fields 100, 700, using acc headings AUT; with omitting subfields 4, 7 (authority identifier and relator code), sorted by amount of occurrences in search set results.
-	SUB subjects: taken from fields 600, 610, 611, 630, 648, 650, 651, 653, 690, using acc headings SUB; omitting subfields 2, 7 (authority identifier and dictionary/thesaurus code) , sorted by amount of occurrences in search set results.
-	GNR genre: taken from fields 655 and 008/position 24-27, 33 (for books – FMT BK recs only). The coded values from 008 field are converted to natural language using genre-abbrev-eng.fix (for English), resp. genre-abbrev-cze.fix (for Czech), using  expanded GNR field, which is indexed. Only 655 field, subfield a is used. Sorted by amount of occurrences in search set results.
-	FLN language: taken from fields 008/positions 35-37 and fields 041. These fields/position are expanded to virtual field LNG, which is transferred from Marc21 codes to natural language names using tab_abbrev
-	FYR year of publishing – taken from 008, 260, 264 Marc21 fields using standard ALEPH expand procedure expand_doc_date_yrr. Then modified by own expansion procedure osu_facets_year.pl, which changes years between 1900-2000 to decades (1900-1909, 1910-1919 etc.) and years before 1900 to centuries (1800-1899, 1700-1799 etc.). Sorted by facet value descending.
-	FAU target audience – taken from field 008 / position  22 (only for records with FMT field values BK, MU, VM; i.e. books, music, and visual material). Modified to natural language using audience-abbrev-eng.fix (for English), resp. audience-abbrev-cze.fix (for Czech), using expanded FAD field, which is indexed. Sorted by amount of occurrences in search set results.

Definitions for particular configuration tables for creating headings, expansion, fixes and definition of facets   

a) `tab00.{lng}` [i.e. tab00.eng, tab00.eng and suchlike according to languages defined]
	Add or check the following lines – definition of acc headings. Note that headings AUT, SUB and might GNR are potentially already defined in your system.

     H AUT   ACC     01 00       00       Authors
     H SUB   ACC     01 00       00       Subjects
     H GNR   ACC     01 00       00       Genre/Form
     H FLN   ACC     01 00       00       Facets-language
     H FYR   ACC     01 00       00       Facets-year

Check the column 5 - Filing procedure (specified in tab_filing), if such filing is defined in your system or modify it according to local usage of filing. Change column 11 – heading name by language version of the table    

b) `tab11_acc`
	Add or check the following lines – definition of acc headings. Note that headings AUT, SUB and might GNR are potentially already defined in your system and might have different subfields, indicators and some definition of subfield filter (column 3)

     100##                    AUT   abcdq0789
     600##                    SUB   -eh468
     610##                    SUB   -h4682
     611##                    SUB   -h4682
     630##                    SUB   adfgklmnoprs097
     648##                    SUB   avxyz27
     650##                    SUB   a27
     651##                    SUB   a27
     653##                    SUB   -68
     655##                    GNR   -wi
     690##                    SUB   a7
     700##                     AUT   abcdklmnopqrstu0789
     LNG##                    FLN   a
     GNR##                    FGN   a
     FYR##                    FYR   a

 c) `tab_expand`
	Add or check the following expansions defined in $data_tab/tab_expand used for this purposed settings

     ACC        fix_doc_do_file_08             language-abbrev.fix
     ACC        fix_doc_do_file_08             genre-abbrev.fix
     ACC        fix_doc_do_file_08             audience-abbrev.fix
     ACC        expand_doc_fix_abbreviation    REPLACE
     ACC        expand_doc_date_yrr
     ACC        osu_facets_year.pl

d) fix/expansion definitions or script used by preceding definition of tab_expand   
      Take/download files `language-abbrev.fix`, `genre-abbrev.fix`, `audience-abbrev.fix` and save them to `$data_tab/import directory`  

Download file `tab_abbrev_LNG_only_cze` – for Czech, or `tab_abbrev_LNG_only_eng` – for English, and copy its content to file `$data_tab/tab_abbrev`. This setting is used for expansion of language code in expanded LNG field to natural language according to Marc21 language code list.

      Download own expansion script `osu_facets_year.pl` and save it to `$aleph_exe` directory. As the $aleph_exe dir is located in “a” branch of ALEPH directory tree, we recommend to save it somewhere else in your own directories and create a symlink to it from $aleph_exe directory. ALEPH version 21 needed for this (cf. [http://knowledge.exlibrisgroup.com/@api/deki/files/27349/Writing_Expand_Routines_in_any_Programing_Language.pptx](http://knowledge.exlibrisgroup.com/@api/deki/files/27349/Writing_Expand_Routines_in_any_Programing_Language.pptx)) 


e) `$data_tab/osu_facets file`, Part II – definition of facets

     !1  2      3 4
     !!!-!!!!!!-!-!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!... ...
     AUT -47    F cze=Autoři;eng=Authors
     SUB -27    F cze=Předměty;eng=Subjects
     FGN a      F cze=Žánr;eng=Genre
     FLN a      F cze=Jazyk;eng=Language
     FYR a      D cze=Rok;eng=Year
     FAD a      F cze=Uživatelské určení;eng=Audience

