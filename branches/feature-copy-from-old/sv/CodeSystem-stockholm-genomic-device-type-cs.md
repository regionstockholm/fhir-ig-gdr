# Stockholm Genomic Device Type CodeSystem - Region Stockholm Genomic Data Repository FHIR Implementation Guide v0.1.0

## CodeSystem: Stockholm Genomic Device Type CodeSystem 

Detta kodsystem refereras i definitionen av följande värdemängder:

* [Stockholm Genomic Device Types](ValueSet-stockholm-genomic-device-type-vs.md)

-------

 [Beskrivning av ovanstående tabell(er)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "stockholm-genomic-device-type-cs",
  "url" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/CodeSystem/stockholm-genomic-device-type-cs",
  "version" : "0.1.0",
  "name" : "StockholmGenomicDeviceTypeCS",
  "title" : "Stockholm Genomic Device Type CodeSystem",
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
  "description" : "Custom code system representing genomic device types from the mindmap.",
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
    "code" : "library-prep-kit",
    "display" : "Library preparation kit"
  },
  {
    "code" : "bait-set",
    "display" : "Bait set"
  },
  {
    "code" : "sequencing-platform",
    "display" : "Gene sequencing platform"
  },
  {
    "code" : "bioinformatic-pipeline",
    "display" : "Bioinformatic pipeline"
  }]
}

```
