# Stockholm Genomic Library Preparation example - Region Stockholm Genomic Data Repository FHIR Implementation Guide v0.1.0

## Exempel Procedure: Stockholm Genomic Library Preparation example

Profil: [Stockholm Genomic Library Preparation](StructureDefinition-stockholm-genomic-procedure-library-preparation.md)

**Stockholm Genomic Library Preparation Extension Panel Name**: Test panel

**Stockholm Genomic Procedure Focus Extension**: [Specimen: identifier = Placer Identifier: SPEC-1001,Filler Identifier: LAB-2001](Specimen-StockholmGenomicSpecimenExample.md)

**partOf**: [Procedure Laboratory procedure (procedure)](Procedure-StockholmGenomicProcedureLaboratoryProcessExample.md)

**status**: Completed

**code**: Specimen preparation (procedure)

**subject**: [Anonym patient Female, Födelsedatum: 1985-01-01 ( urn:oid:1.2.3.4.5#P-1001)](Patient-StockholmGenomicPatientExample.md)

### Performers

| | | |
| :--- | :--- | :--- |
| - | **Actor** | **OnBehalfOf** |
| * | Identifier:`https://example.org/fhir/NamingSystem/organization`/example-laboratory | Identifier:`https://example.org/fhir/NamingSystem/organization`/example-requester |

**usedReference**: [Device: extension = urn:placeholder:device-documentation:bioinformatics-pipeline; identifier = UUID:1b6b25f0-1a1f-4b66-9c3e-9df2a9c6d0a1; status = active; manufacturer = Laboratory - Bioinformatics; serialNumber = BIOINF-PIPELINE-0001; type = Bioinformatic pipeline](Device-BioinformaticsPipelineDevice-Example.md)



## Resource Content

```json
{
  "resourceType" : "Procedure",
  "id" : "StockholmGenomicProcedureLibraryPreparationExample",
  "meta" : {
    "profile" : ["https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-procedure-library-preparation"]
  },
  "extension" : [{
    "url" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-library-preparation-extension-panel-name",
    "valueString" : "Test panel"
  },
  {
    "url" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-procedure-extension-focus",
    "valueReference" : {
      "reference" : "Specimen/StockholmGenomicSpecimenExample"
    }
  }],
  "partOf" : [{
    "reference" : "Procedure/StockholmGenomicProcedureLaboratoryProcessExample"
  }],
  "status" : "completed",
  "code" : {
    "coding" : [{
      "system" : "http://snomed.info/sct",
      "code" : "56245008",
      "display" : "Specimen preparation (procedure)"
    }]
  },
  "subject" : {
    "reference" : "Patient/StockholmGenomicPatientExample"
  },
  "performer" : [{
    "actor" : {
      "type" : "Organization",
      "identifier" : {
        "system" : "https://example.org/fhir/NamingSystem/organization",
        "value" : "example-laboratory"
      }
    },
    "onBehalfOf" : {
      "type" : "Organization",
      "identifier" : {
        "system" : "https://example.org/fhir/NamingSystem/organization",
        "value" : "example-requester"
      }
    }
  }],
  "usedReference" : [{
    "reference" : "Device/BioinformaticsPipelineDevice-Example"
  }]
}

```
