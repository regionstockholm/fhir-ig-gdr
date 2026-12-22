# Stockholm Genomic Specimen Source - Region Stockholm Genomic Data Repository FHIR Implementation Guide v0.1.0

## ValueSet: Stockholm Genomic Specimen Source (Experimentell) 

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
  "id" : "stockholm-genomic-specimen-source",
  "url" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/ValueSet/stockholm-genomic-specimen-source",
  "version" : "0.1.0",
  "name" : "StockholmGenomicSpecimenSourceVS",
  "title" : "Stockholm Genomic Specimen Source",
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
  "description" : "Original biological material from which the material used for genomic analysis was obtained. For example, DNA may be extracted from a peripheral blood specimen.",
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
      }]
    }]
  }
}

```
