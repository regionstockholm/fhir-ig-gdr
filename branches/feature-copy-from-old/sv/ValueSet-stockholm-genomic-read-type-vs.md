# Stockholm Genomic Read Type ValueSet - Region Stockholm Genomic Data Repository FHIR Implementation Guide v0.1.0

## ValueSet: Stockholm Genomic Read Type ValueSet 

 **References** 

* [Stockholm Genomic Nucleic Acid Sequencing Extension Read Cycle](StructureDefinition-stockholm-genomic-nas-read-cycle.md)

### Logisk definition (CLD)

 

### Expansion

-------

 [Beskrivning av ovanstående tabell(er)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "stockholm-genomic-read-type-vs",
  "url" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/ValueSet/stockholm-genomic-read-type-vs",
  "version" : "0.1.0",
  "name" : "StockholmGenomicNucleicAcidSequencingReadTypeVS",
  "title" : "Stockholm Genomic Read Type ValueSet",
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
  "description" : "Allowed read types for sequencing parameters.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "SE",
      "display" : "Sweden"
    }]
  }],
  "compose" : {
    "include" : [{
      "system" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/CodeSystem/stockholm-genomic-read-type-cs"
    }]
  }
}

```
