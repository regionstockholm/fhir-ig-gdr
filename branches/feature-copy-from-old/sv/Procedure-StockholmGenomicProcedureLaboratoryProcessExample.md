# Stockholm Genomic Laboratory Process example - Region Stockholm Genomic Data Repository FHIR Implementation Guide v0.1.0

## Exempel Procedure: Stockholm Genomic Laboratory Process example

Profil: [Stockholm Genomic ProcedureLaboratory Process](StructureDefinition-stockholm-genomic-procedure-laboratory-process.md)

**Stockholm Genomic Procedure Extension Library Preparation**: [Procedure Specimen preparation (procedure)](Procedure-StockholmGenomicProcedureLibraryPreparationExample.md)

**Stockholm Genomic Procedure Extension Nucleic Acid Sequencing**: [Procedure: extension = ->DocumentReference: status = current,100000,,->Specimen: identifier = Placer Identifier: SPEC-1001,Filler Identifier: LAB-2001; status = completed; category = Nucleic acid sequencing (procedure)](Procedure-StockholmGenomicProcedureNucleicAcidSequencingExample.md)

**Stockholm Genomic Procedure Focus Extension**: [Specimen: identifier = Placer Identifier: SPEC-1001,Filler Identifier: LAB-2001](Specimen-StockholmGenomicSpecimenExample.md)

**status**: Completed

**code**: Laboratory procedure (procedure)

**subject**: [Anonym patient Female, Födelsedatum: 1985-01-01 ( urn:oid:1.2.3.4.5#P-1001)](Patient-StockholmGenomicPatientExample.md)

### Performers

| | | |
| :--- | :--- | :--- |
| - | **Actor** | **OnBehalfOf** |
| * | Identifier:`https://example.org/fhir/NamingSystem/organization`/example-laboratory | Identifier:`https://example.org/fhir/NamingSystem/organization`/example-requester |



## Resource Content

```json
{
  "resourceType" : "Procedure",
  "id" : "StockholmGenomicProcedureLaboratoryProcessExample",
  "meta" : {
    "profile" : ["https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-procedure-laboratory-process"]
  },
  "extension" : [{
    "url" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/StockholmGenomicProcedureExtensionLibraryPreparation",
    "valueReference" : {
      "reference" : "Procedure/StockholmGenomicProcedureLibraryPreparationExample"
    }
  },
  {
    "url" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-procedure-extension-nucleic-acid-sequencing",
    "valueReference" : {
      "reference" : "Procedure/StockholmGenomicProcedureNucleicAcidSequencingExample"
    }
  },
  {
    "url" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-procedure-extension-focus",
    "valueReference" : {
      "reference" : "Specimen/StockholmGenomicSpecimenExample"
    }
  }],
  "status" : "completed",
  "code" : {
    "coding" : [{
      "system" : "http://snomed.info/sct",
      "code" : "108252007",
      "display" : "Laboratory procedure (procedure)"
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
  }]
}

```
