Working policy to validate HIVE vocabularies

A REST service is available that can query for http:// URIs representing concepts in a SKOS vocabulary, stored in the HIVE system.

For example, here is an XML representation of a 'concept' in the UAT vocabulary for a given URI:

```XML
<hiveConcept uri="http://purl.org/astronomy/uat#T100"><altLabel>Particle astrophysics</altLabel><broader uri="Interdisciplinary astronomy"><label>http://purl.org/astronomy/uat# T828</label></broader><label>Astroparticle physics</label><narrower uri="Gamma rays"><label>http://purl.org/astronomy/uat# T635</label></narrower><narrower uri="Urca process"><label>http://purl.org/astronomy/uat# T1817</label></narrower><narrower uri="Cosmological neutrinos"><label>http://purl.org/astronomy/uat# T351</label></narrower><narrower uri="Gravitational waves"><label>http://purl.org/astronomy/uat# T689</label></narrower><narrower uri="Neutrino oscillation"><label>http://purl.org/astronomy/uat# T1125</label></narrower><narrower uri="Solar neutrinos"><label>http://purl.org/astronomy/uat# T1553</label></narrower><narrower uri="Cosmic rays"><label>http://purl.org/astronomy/uat# T342</label></narrower><narrower uri="Supernova neutrinos"><label>http://purl.org/astronomy/uat# T1719</label></narrower><related uri="Dark matter"><label>http://purl.org/astronomy/uat# T372</label></related><vocabName>uat</vocabName></hiveConcept>


```

These URIs may be applied to iRODS data objects using the AVU mechanism, where the AVU attribute is the vocabulary URI, and the AVU unit is a special marker that indicates that the AVU is a resolvable URI.

An example validation rule utilizes this REST service to iterate over iRODS collections, validating the terms as being valid SKOS references, generating a report on invalid terms.


```

validateDataObjectOntologies {

#Compare the metadata attributes on the collection with value "null" with the attributes on the files in the collection

#List all missing metadata on the files in the collection

  *Coll= "/$rodsZoneClient/home/$userNameClient" ++ "%";

  *Q1 = select COLL_NAME where COLL_NAME like '*Coll';

  writeLine("stdout","Metadata validation report");        

#Loop over collections 

  foreach(*R1 in *Q1) {
    *C = *R1.COLL_NAME;
    *Q2 = select order_asc(META_COLL_ATTR_NAME) where COLL_NAME = '*C' and META_COLL_ATTR_UNITS = 'iRODSUserTagging:HIVE:VocabularyTerm';
    *Q3 = select DATA_NAME where COLL_NAME = '*C';

    foreach (*R3 in *Q3) {
	*File = *R3.DATA_NAME;
	#writeLine("stdout","*File has *R3");

	*Q4 = select order_asc(META_DATA_ATTR_NAME) where COLL_NAME = '*C' and DATA_NAME = '*File' and META_DATA_ATTR_UNITS ='iRODSUserTagging:HIVE:VocabularyTerm';

        foreach(*R4 in *Q4) {
      	  *Name = *R4.META_DATA_ATTR_NAME;
          #writeLine("stdout","*C/*File has *R4 ... validating");
	 msiCurlUrlEncodeString(*Name, *encodedUrl);
	  *url = "http://localhost:8080/hive-voccabservice-rest-1.0-SNAPSHOT/rest/concept/uat/concept?uri=" ++  str(*encodedUrl);
	  #writeLine("stdout", "url is *url");
	
	  msiCurlGetStr(*url, *outStr);

	  if (*outStr like "\*DataNotFoundException\*") then {
		writeLine("stdout", "*C/*File has uri *Name that is not in a valid ontology");
	  } 
        }
    }
 }
}

INPUT null
OUTPUT ruleExecOut




```

Here is an example output when two data objects are annotated, one with an invalid term:

```Shell
test1@ubuntu:~/workspace/rule_workbench$ irule -F validate_data_object_ontologies.r
Metadata validation report
/fedZone1/home/rods/hive/libmsiCurlGetObj.cpp has uri http://purl.org/astronomy/uat#TT888 that is not in a valid ontology
```

