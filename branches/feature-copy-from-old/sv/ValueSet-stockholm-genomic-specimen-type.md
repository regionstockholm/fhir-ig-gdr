# Stockholm Genomic Specimen Type - Region Stockholm Genomic Data Repository FHIR Implementation Guide v0.1.0

## ValueSet: Stockholm Genomic Specimen Type (Experimentell) 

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
  "id" : "stockholm-genomic-specimen-type",
  "url" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/ValueSet/stockholm-genomic-specimen-type",
  "version" : "0.1.0",
  "name" : "StockholmGenomicSpecimenTypeVS",
  "title" : "Stockholm Genomic Specimen Type",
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
  "description" : "Types of material used for genomic analysis. In this draft, the scope is extracted nucleic acid material.",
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
    }]
  }
}

```
