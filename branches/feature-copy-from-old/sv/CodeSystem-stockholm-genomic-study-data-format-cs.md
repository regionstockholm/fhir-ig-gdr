# Stockholm Genomic Study Data Format Code System - Region Stockholm Genomic Data Repository FHIR Implementation Guide v0.1.0

## CodeSystem: Stockholm Genomic Study Data Format Code System 

Detta kodsystem refereras i definitionen av följande värdemängder:

* [Stockholm Genomic Study Data Format ValueSet](ValueSet-stockholm-genomic-study-data-format-vs.md)

-------

 [Beskrivning av ovanstående tabell(er)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "stockholm-genomic-study-data-format-cs",
  "url" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/CodeSystem/stockholm-genomic-study-data-format-cs",
  "version" : "0.1.0",
  "name" : "StockholmGenomicStudyDataFormatCS",
  "title" : "Stockholm Genomic Study Data Format Code System",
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
  "description" : "Local Stockholm-specific genomic study data format codes.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "SE",
      "display" : "Sweden"
    }]
  }],
  "caseSensitive" : false,
  "content" : "complete",
  "count" : 4,
  "concept" : [{
    "code" : "fastQ",
    "display" : "FASTQ"
  },
  {
    "code" : "spring",
    "display" : "SPRING"
  },
  {
    "code" : "pedigree",
    "display" : "PED"
  },
  {
    "code" : "config",
    "display" : "CONFIG"
  }]
}

```
