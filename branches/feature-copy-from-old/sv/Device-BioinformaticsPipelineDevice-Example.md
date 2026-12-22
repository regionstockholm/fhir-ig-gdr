# Bioinformatic pipeline device - example - Region Stockholm Genomic Data Repository FHIR Implementation Guide v0.1.0

## Exempel Device: Bioinformatic pipeline device - example

Profil: [Stockholm Device](StructureDefinition-stockholm-genomic-device.md)

**Stockholm Genomic Extension Device Documentation**: urn:placeholder:device-documentation:bioinformatics-pipeline

**identifier**: [Uniform Resource Identifier (URI)](http://terminology.hl7.org/6.1.0/NamingSystem-uri.html)/urn:uuid:1b6b25f0-1a1f-4b66-9c3e-9df2a9c6d0a1

**status**: Active

**manufacturer**: Laboratory - Bioinformatics

**serialNumber**: BIOINF-PIPELINE-0001

### DeviceNames

| | | |
| :--- | :--- | :--- |
| - | **Name** | **Type** |
| * | GDR Bioinformatic Variant Calling Pipeline | Model name |

**type**: Bioinformatic pipeline

### Versions

| | |
| :--- | :--- |
| - | **Value** |
| * | v2.3.1 |



## Resource Content

```json
{
  "resourceType" : "Device",
  "id" : "BioinformaticsPipelineDevice-Example",
  "meta" : {
    "profile" : ["https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-device"]
  },
  "extension" : [{
    "url" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-extension-device-documentation",
    "valueUri" : "urn:placeholder:device-documentation:bioinformatics-pipeline"
  }],
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:uuid:1b6b25f0-1a1f-4b66-9c3e-9df2a9c6d0a1"
  }],
  "status" : "active",
  "manufacturer" : "Laboratory - Bioinformatics",
  "serialNumber" : "BIOINF-PIPELINE-0001",
  "deviceName" : [{
    "name" : "GDR Bioinformatic Variant Calling Pipeline",
    "type" : "model-name"
  }],
  "type" : {
    "coding" : [{
      "system" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/CodeSystem/stockholm-genomic-device-type-cs",
      "code" : "bioinformatic-pipeline",
      "display" : "Bioinformatic pipeline"
    }],
    "text" : "Bioinformatic pipeline"
  },
  "version" : [{
    "value" : "v2.3.1"
  }]
}

```
