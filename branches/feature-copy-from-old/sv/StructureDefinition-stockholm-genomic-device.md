# Stockholm Device - Region Stockholm Genomic Data Repository FHIR Implementation Guide v0.1.0

## Resursprofil: Stockholm Device 

**Användningar:**

* Använd denna Profil: [Stockholm Genomic Submission Bundle](StructureDefinition-stockholm-genomic-bundle.md)
* Referera till denna Profil: [Stockholm Genomic Library Preparation](StructureDefinition-stockholm-genomic-procedure-library-preparation.md), [Stockholm Nucleic Acid Sequencing](StructureDefinition-stockholm-genomic-procedure-nucleic-acid-sequencing.md) and [Stockholm Genomic Study Analysis Procedure](StructureDefinition-stockholm-genomic-study-analysis-procedure.md)
* Exempel för denna Profil: [Device/BioinformaticsPipelineDevice-Example](Device-BioinformaticsPipelineDevice-Example.md) and [Device/NanoporeSequencingPlatform-Example](Device-NanoporeSequencingPlatform-Example.md)
* CapabilityStatements som använder denna Profil: [GDR Capability Statement](CapabilityStatement-GDRCapabilityStatement.md)

Du kan också kontrollera [användningar i FHIR IG-statistiken](https://packages2.fhir.org/xig/resource/regionstockholm.gdr|current/StructureDefinition/StructureDefinition-stockholm-genomic-device.json)

### Formella vyer av profilinnehåll

 [Beskrivningsdifferentialer, ögonblicksbilder och andra representationer](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

*  [Tabell med nyckelelement](#tabs-key) 
*  [Differentialtabell](#tabs-diff) 
*  [Ögonblicksbildstabell](#tabs-snap) 
*  [Statistik/referenser](#tabs-summ) 
*  [Alla](#tabs-all) 

#### Terminologibindningar

#### Begränsningar

Denna struktur är härledd från [Device](http://hl7.org/fhir/R4/device.html) 

#### Terminologibindningar (differential)

#### Terminologibindningar

#### Begränsningar

Denna struktur är härledd från [Device](http://hl7.org/fhir/R4/device.html) 

 **Vy med nyckelelement** 

#### Terminologibindningar

#### Begränsningar

 **Differentialvy** 

Denna struktur är härledd från [Device](http://hl7.org/fhir/R4/device.html) 

#### Terminologibindningar (differential)

 **ÖgonblicksbildsvyView** 

#### Terminologibindningar

#### Begränsningar

Denna struktur är härledd från [Device](http://hl7.org/fhir/R4/device.html) 

 

Andra representationer av profilen: [CSV](../StructureDefinition-stockholm-genomic-device.csv), [Excel](../StructureDefinition-stockholm-genomic-device.xlsx), [Schematron](../StructureDefinition-stockholm-genomic-device.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "stockholm-genomic-device",
  "url" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-device",
  "version" : "0.1.0",
  "name" : "StockholmGenomicDevice",
  "title" : "Stockholm Device",
  "status" : "draft",
  "date" : "2026-12-22T11:24:06+00:00",
  "publisher" : "Region Stockholm",
  "contact" : [{
    "name" : "Region Stockholm",
    "telecom" : [{
      "system" : "url",
      "value" : "https://www.regionstockholm.se"
    }]
  }],
  "description" : "Profile for devices and software systems used in genomic workflows, including sequencing platforms and bioinformatics pipelines referenced by procedures and analyses.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "SE",
      "display" : "Sweden"
    }]
  }],
  "purpose" : "The purpose of this devvice profile is to store structured information about devices used to perform the Genomic Test",
  "fhirVersion" : "4.0.1",
  "mapping" : [{
    "identity" : "rim",
    "uri" : "http://hl7.org/v3",
    "name" : "RIM Mapping"
  },
  {
    "identity" : "w5",
    "uri" : "http://hl7.org/fhir/fivews",
    "name" : "FiveWs Pattern Mapping"
  },
  {
    "identity" : "udi",
    "uri" : "http://fda.gov/UDI",
    "name" : "UDI Mapping"
  }],
  "kind" : "resource",
  "abstract" : false,
  "type" : "Device",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/Device",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "Device.extension",
      "path" : "Device.extension",
      "slicing" : {
        "discriminator" : [{
          "type" : "value",
          "path" : "url"
        }],
        "ordered" : false,
        "rules" : "open"
      }
    },
    {
      "id" : "Device.extension:documentation",
      "path" : "Device.extension",
      "sliceName" : "documentation",
      "short" : "Documentation links for the device",
      "definition" : "Optional references or identifiers to supporting device documentation used for interpretation and traceability.",
      "min" : 0,
      "max" : "*",
      "type" : [{
        "code" : "Extension",
        "profile" : ["https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-extension-device-documentation"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "Device.identifier",
      "path" : "Device.identifier",
      "short" : "Business identifiers for the device or software",
      "definition" : "Identifiers that uniquely identify a physical device or analytical system in the local ecosystem.",
      "mustSupport" : true
    },
    {
      "id" : "Device.udiCarrier",
      "path" : "Device.udiCarrier",
      "mustSupport" : true
    },
    {
      "id" : "Device.status",
      "path" : "Device.status",
      "short" : "Operational device status",
      "definition" : "Indicates whether the device is active, inactive, or entered in error at the time of use.",
      "binding" : {
        "strength" : "required",
        "valueSet" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/ValueSet/stockholm-genomic-device-status-vs"
      }
    },
    {
      "id" : "Device.manufacturer",
      "path" : "Device.manufacturer",
      "mustSupport" : true
    },
    {
      "id" : "Device.serialNumber",
      "path" : "Device.serialNumber",
      "mustSupport" : true
    },
    {
      "id" : "Device.deviceName",
      "path" : "Device.deviceName",
      "mustSupport" : true
    },
    {
      "id" : "Device.type",
      "path" : "Device.type",
      "short" : "Classified device type used in genomics",
      "definition" : "Coded device type describing the platform, instrument, or software category used in the workflow.",
      "mustSupport" : true,
      "binding" : {
        "strength" : "required",
        "valueSet" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/ValueSet/stockholm-genomic-device-type-vs"
      }
    },
    {
      "id" : "Device.version",
      "path" : "Device.version",
      "mustSupport" : true
    }]
  }
}

```
