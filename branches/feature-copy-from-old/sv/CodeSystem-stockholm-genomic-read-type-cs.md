# Stockholm Genomic Read Type CodeSystem - Region Stockholm Genomic Data Repository FHIR Implementation Guide v0.1.0

## CodeSystem: Stockholm Genomic Read Type CodeSystem 

Detta kodsystem refereras i definitionen av följande värdemängder:

* [Stockholm Genomic Read Type ValueSet](ValueSet-stockholm-genomic-read-type-vs.md)

-------

 [Beskrivning av ovanstående tabell(er)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "stockholm-genomic-read-type-cs",
  "url" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/CodeSystem/stockholm-genomic-read-type-cs",
  "version" : "0.1.0",
  "name" : "StockholmGenomicReadTypeCS",
  "title" : "Stockholm Genomic Read Type CodeSystem",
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
  "description" : "Read type used in nucleic acid sequencing quality parameters.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "SE",
      "display" : "Sweden"
    }]
  }],
  "caseSensitive" : false,
  "content" : "complete",
  "count" : 2,
  "concept" : [{
    "code" : "PE",
    "display" : "Paired-end read"
  },
  {
    "code" : "SE",
    "display" : "Single-end read"
  }]
}

```
