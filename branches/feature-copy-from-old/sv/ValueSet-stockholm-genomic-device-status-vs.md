# Stockholm Allowed Device Statuses - Region Stockholm Genomic Data Repository FHIR Implementation Guide v0.1.0

## ValueSet: Stockholm Allowed Device Statuses 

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
  "id" : "stockholm-genomic-device-status-vs",
  "url" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/ValueSet/stockholm-genomic-device-status-vs",
  "version" : "0.1.0",
  "name" : "StockholmGenomicDeviceStatusVS",
  "title" : "Stockholm Allowed Device Statuses",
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
  "description" : "Restricts Device.status to active or inactive.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "SE",
      "display" : "Sweden"
    }]
  }],
  "compose" : {
    "include" : [{
      "system" : "http://hl7.org/fhir/device-status",
      "version" : "4.0.1",
      "concept" : [{
        "code" : "active"
      },
      {
        "code" : "inactive"
      }]
    }]
  }
}

```
