# Stockholm Genomic Draft Code System - Region Stockholm Genomic Data Repository FHIR Implementation Guide v0.1.0

## CodeSystem: Stockholm Genomic Draft Code System (Experimentell) 

Detta kodsystem refereras i definitionen av följande värdemängder:

* [Stockholm Genomic Analysis Focus](ValueSet-stockholm-genomic-analysis-focus.md)
* [Stockholm Genomic Analysis Method](ValueSet-stockholm-genomic-analysis-method.md)
* [Stockholm Genomic Specimen Source](ValueSet-stockholm-genomic-specimen-source.md)
* [Stockholm Genomic Specimen Type](ValueSet-stockholm-genomic-specimen-type.md)

-------

 [Beskrivning av ovanstående tabell(er)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "stockholm-genomic-draft-cs",
  "url" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/CodeSystem/stockholm-genomic-draft-cs",
  "version" : "0.1.0",
  "name" : "StockholmGenomicDraftCS",
  "title" : "Stockholm Genomic Draft Code System",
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
  "description" : "Provisional codes used by draft genomic value sets. The codes and their intended meanings require terminology review before use.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "SE",
      "display" : "Sweden"
    }]
  }],
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 21,
  "concept" : [{
    "code" : "germline-variation"
  },
  {
    "code" : "somatic-variation"
  },
  {
    "code" : "metagenomic"
  },
  {
    "code" : "whole-genome-sequencing"
  },
  {
    "code" : "whole-exome-sequencing"
  },
  {
    "code" : "whole-transcriptome-sequencing"
  },
  {
    "code" : "gene-panel-sequencing"
  },
  {
    "code" : "chromosomal-microarray-analysis"
  },
  {
    "code" : "methylation-array-analysis"
  },
  {
    "code" : "optical-genome-mapping"
  },
  {
    "code" : "blood-source"
  },
  {
    "code" : "bone-marrow-source"
  },
  {
    "code" : "tissue-source"
  },
  {
    "code" : "saliva-source"
  },
  {
    "code" : "urine-source"
  },
  {
    "code" : "buccal-swab-source"
  },
  {
    "code" : "muscle-source"
  },
  {
    "code" : "dna-material"
  },
  {
    "code" : "rna-material"
  },
  {
    "code" : "cfdna-material"
  },
  {
    "code" : "miRNA-material"
  }]
}

```
