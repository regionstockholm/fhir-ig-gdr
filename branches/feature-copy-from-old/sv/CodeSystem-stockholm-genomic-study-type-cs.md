# Stockholm Genomic Study Type CodeSystem - Region Stockholm Genomic Data Repository FHIR Implementation Guide v0.1.0

## CodeSystem: Stockholm Genomic Study Type CodeSystem 

Detta kodsystem refereras i definitionen av följande värdemängder:

* [Stockholm Genomic Study Type ValueSet](ValueSet-Stockholm-genomic-study-type-vs.md)

-------

 [Beskrivning av ovanstående tabell(er)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "stockholm-genomic-study-type-cs",
  "url" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/CodeSystem/stockholm-genomic-study-type-cs",
  "version" : "0.1.0",
  "name" : "StockholmGenomicStudyTypeCS",
  "title" : "Stockholm Genomic Study Type CodeSystem",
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
  "description" : "Local Stockholm-specific genomic study type codes.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "SE",
      "display" : "Sweden"
    }]
  }],
  "caseSensitive" : false,
  "content" : "complete",
  "count" : 7,
  "concept" : [{
    "code" : "wgs",
    "display" : "Whole Genome Sequencing"
  },
  {
    "code" : "wes",
    "display" : "Whole Exome Sequencing"
  },
  {
    "code" : "panel",
    "display" : "Panel Sequencing"
  },
  {
    "code" : "wts",
    "display" : "Whole Transcriptome Sequencing"
  },
  {
    "code" : "cma",
    "display" : "Clinical Microarray"
  },
  {
    "code" : "methylation",
    "display" : "Methylation Array"
  },
  {
    "code" : "ogm",
    "display" : "Optical Genome Mapping"
  }]
}

```
