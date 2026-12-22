# Stockholm Genomic Analysis Method - Region Stockholm Genomic Data Repository FHIR Implementation Guide v0.1.0

## ValueSet: Stockholm Genomic Analysis Method (Experimentell) 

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
  "id" : "stockholm-genomic-analysis-method",
  "url" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/ValueSet/stockholm-genomic-analysis-method",
  "version" : "0.1.0",
  "name" : "StockholmGenomicAnalysisMethodVS",
  "title" : "Stockholm Genomic Analysis Method",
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
  "description" : "Techniques used to perform genomic analyses.\r\nThe concepts describe the analysis method, rather than the complete\r\nlaboratory procedure or its execution status.",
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
      }]
    }]
  }
}

```
