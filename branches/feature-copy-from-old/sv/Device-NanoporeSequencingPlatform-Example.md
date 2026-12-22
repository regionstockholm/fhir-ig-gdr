# Nanopore sequencing platform - example - Region Stockholm Genomic Data Repository FHIR Implementation Guide v0.1.0

## Exempel Device: Nanopore sequencing platform - example

Profil: [Stockholm Device](StructureDefinition-stockholm-genomic-device.md)

**Stockholm Genomic Extension Device Documentation**: urn:placeholder:device-documentation:nanopore-platform

**status**: Active

**manufacturer**: Oxford Nanopore Technologies

**serialNumber**: ONT-GRIDION-012345

### DeviceNames

| | | |
| :--- | :--- | :--- |
| - | **Name** | **Type** |
| * | GridION Mk1 | Model name |

**type**: Gene sequencing platform

### Versions

| | |
| :--- | :--- |
| - | **Value** |
| * | Instrument software v23.05.6 |



## Resource Content

```json
{
  "resourceType" : "Device",
  "id" : "NanoporeSequencingPlatform-Example",
  "meta" : {
    "profile" : ["https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-device"]
  },
  "extension" : [{
    "url" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-extension-device-documentation",
    "valueUri" : "urn:placeholder:device-documentation:nanopore-platform"
  }],
  "status" : "active",
  "manufacturer" : "Oxford Nanopore Technologies",
  "serialNumber" : "ONT-GRIDION-012345",
  "deviceName" : [{
    "name" : "GridION Mk1",
    "type" : "model-name"
  }],
  "type" : {
    "coding" : [{
      "system" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/CodeSystem/stockholm-genomic-device-type-cs",
      "code" : "sequencing-platform",
      "display" : "Gene sequencing platform"
    }]
  },
  "version" : [{
    "value" : "Instrument software v23.05.6"
  }]
}

```
