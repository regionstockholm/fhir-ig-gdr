# Stockholm Nucleic Acid Sequencing example - Region Stockholm Genomic Data Repository FHIR Implementation Guide v0.1.0

## Exempel Procedure: Stockholm Nucleic Acid Sequencing example

Profil: [Stockholm Nucleic Acid Sequencing](StructureDefinition-stockholm-genomic-procedure-nucleic-acid-sequencing.md)

**Stockholm Genomic Procedure Nucleic Acid Sequencing Result**: [DocumentReference: status = current](DocumentReference-StockholmGenomicDataFileExample.md)

**Stockholm Genomic Nucleic Acid Sequencing Extension Number of Reads**: 100000

> **Stockholm Genomic Nucleic Acid Sequencing Extension Read Cycle**
* cycle-count: 151
* read-type: Paired-end read

**Stockholm Genomic Procedure Focus Extension**: [Specimen: identifier = Placer Identifier: SPEC-1001,Filler Identifier: LAB-2001](Specimen-StockholmGenomicSpecimenExample.md)

**partOf**: [Procedure Laboratory procedure (procedure)](Procedure-StockholmGenomicProcedureLaboratoryProcessExample.md)

**status**: Completed

**category**: Nucleic acid sequencing (procedure)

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
  "id" : "StockholmGenomicProcedureNucleicAcidSequencingExample",
  "meta" : {
    "profile" : ["https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-procedure-nucleic-acid-sequencing"]
  },
  "extension" : [{
    "url" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-nucleic-acid-sequencing-extension-result",
    "valueReference" : {
      "reference" : "DocumentReference/StockholmGenomicDataFileExample"
    }
  },
  {
    "url" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-nas-number-of-reads",
    "valueInteger" : 100000
  },
  {
    "extension" : [{
      "url" : "cycle-count",
      "valueInteger" : 151
    },
    {
      "url" : "read-type",
      "valueCodeableConcept" : {
        "coding" : [{
          "system" : "https://pub.regionstockholm.se/fhir/gdr/CodeSystem/stockholm-genomic-read-type-cs",
          "code" : "PE",
          "display" : "Paired-end read"
        }],
        "text" : "Paired-end read"
      }
    }],
    "url" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-nas-read-cycle"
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
  "category" : {
    "coding" : [{
      "system" : "http://snomed.info/sct",
      "code" : "117040002",
      "display" : "Nucleic acid sequencing (procedure)"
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
