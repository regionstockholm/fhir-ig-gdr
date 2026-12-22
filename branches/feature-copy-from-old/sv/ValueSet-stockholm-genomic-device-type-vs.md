# Stockholm Genomic Device Types - Region Stockholm Genomic Data Repository FHIR Implementation Guide v0.1.0

## ValueSet: Stockholm Genomic Device Types 

 **References** 

* [Stockholm Device](StructureDefinition-stockholm-genomic-device.md)

### Logisk definition (CLD)

 

### Expansion

-------

 [Beskrivning av ovanstående tabell(er)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "stockholm-genomic-device-type-vs",
  "url" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/ValueSet/stockholm-genomic-device-type-vs",
  "version" : "0.1.0",
  "name" : "StockholmGenomicDeviceTypeVS",
  "title" : "Stockholm Genomic Device Types",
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
  "description" : "Allowed types of genomic devices at Stockholm.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "SE",
      "display" : "Sweden"
    }]
  }],
  "compose" : {
    "include" : [{
      "system" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/CodeSystem/stockholm-genomic-device-type-cs"
    }]
  }
}

```
