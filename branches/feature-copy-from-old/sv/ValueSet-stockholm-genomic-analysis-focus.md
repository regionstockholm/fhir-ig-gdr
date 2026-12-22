# Stockholm Genomic Analysis Focus - Region Stockholm Genomic Data Repository FHIR Implementation Guide v0.1.0

## ValueSet: Stockholm Genomic Analysis Focus (Experimentell) 

 **References** 

Denna värdemängd används inte här; den kan användas på andra ställen (t.ex. specifikationer och/eller implementationer som använder detta innehåll)

### Logisk definition (CLD)

 

### Expansion

-------

 [Beskrivning av ovanstående tabell(er)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "stockholm-genomic-analysis-focus",
  "url" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/ValueSet/stockholm-genomic-analysis-focus",
  "version" : "0.1.0",
  "name" : "StockholmGenomicAnalysisFocusVS",
  "title" : "Stockholm Genomic Analysis Focus",
  "status" : "draft",
  "experimental" : true,
  "date" : "2026-12-22T11:24:06+00:00",
  "publisher" : "Region Stockholm",
  "contact" : [{
    "name" : "Region Stockholm",
    "telecom" : [{
      "system" : "url",
      "value" : "https://www.regionstockholm.se"
    }]
  }],
  "description" : "Biological target or scope of a genomic analysis.\r\nThe members are provisional and require review to confirm the intended\r\nscope of analysis focus.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "SE",
      "display" : "Sweden"
    }]
  }],
  "compose" : {
    "include" : [{
      "system" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/CodeSystem/stockholm-genomic-draft-cs",
      "concept" : [{
        "code" : "germline-variation"
      },
      {
        "code" : "somatic-variation"
      },
      {
        "code" : "metagenomic"
      }]
    }]
  }
}

```
