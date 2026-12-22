# Stockholm Genomic Study Type ValueSet - Region Stockholm Genomic Data Repository FHIR Implementation Guide v0.1.0

## ValueSet: Stockholm Genomic Study Type ValueSet 

 **References** 

* [Stockholm Genomic Study](StructureDefinition-Stockholm-genomic-study-procedure.md)

### Logisk definition (CLD)

 

### Expansion

-------

 [Beskrivning av ovanstående tabell(er)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "Stockholm-genomic-study-type-vs",
  "url" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/ValueSet/Stockholm-genomic-study-type-vs",
  "version" : "0.1.0",
  "name" : "StockholmGenomicStudyTypeVS",
  "title" : "Stockholm Genomic Study Type ValueSet",
  "status" : "draft",
  "experimental" : false,
  "date" : "2026-12-22T11:24:06+00:00",
  "publisher" : "Region Stockholm",
  "contact" : [{
    "name" : "Region Stockholm",
    "telecom" : [{
      "system" : "url",
      "value" : "https://www.regionstockholm.se"
    }]
  }],
  "description" : "Value set for genomic study types used in the Stockholm GDR implementation guide. Initial SNOMED CT bindings are included for common sequencing and genomics-analysis concepts and should be validated against the local SNOMED edition before production use.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "SE",
      "display" : "Sweden"
    }]
  }],
  "copyright" : "This value set includes content from SNOMED CT, which is copyright © 2002+ International Health",
  "compose" : {
    "include" : [{
      "system" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/CodeSystem/stockholm-genomic-study-type-cs"
    },
    {
      "system" : "http://snomed.info/sct",
      "filter" : [{
        "property" : "concept",
        "op" : "descendent-of",
        "value" : "363679005"
      }]
    },
    {
      "system" : "http://snomed.info/sct",
      "filter" : [{
        "property" : "concept",
        "op" : "descendent-of",
        "value" : "394743007"
      }]
    },
    {
      "system" : "http://snomed.info/sct",
      "filter" : [{
        "property" : "concept",
        "op" : "descendent-of",
        "value" : "708168004"
      }]
    }]
  }
}

```
