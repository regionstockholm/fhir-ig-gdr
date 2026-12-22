# Stockholm Genomic Study example - Region Stockholm Genomic Data Repository FHIR Implementation Guide v0.1.0

## Exempel Procedure: Stockholm Genomic Study example

Profil: [Stockholm Genomic Study](StructureDefinition-Stockholm-genomic-study-procedure.md)

**Stockholm Genomic Procedure Extension Laboratory Process**: [Procedure Laboratory procedure (procedure)](Procedure-StockholmGenomicProcedureLaboratoryProcessExample.md)

**identifier**: `https://example.org/fhir/NamingSystem/laboratory-case`/CASE-1001

**status**: Completed

**category**: Laboratory

**code**: Whole Genome Sequencing

**subject**: [Anonym patient Female, Födelsedatum: 1985-01-01 ( urn:oid:1.2.3.4.5#P-1001)](Patient-StockholmGenomicPatientExample.md)



## Resource Content

```json
{
  "resourceType" : "Procedure",
  "id" : "StockholmGenomicStudyProcedureExample",
  "meta" : {
    "profile" : ["https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/Stockholm-genomic-study-procedure"]
  },
  "extension" : [{
    "url" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-procedure-extension-laboratory-process",
    "valueReference" : {
      "reference" : "Procedure/StockholmGenomicProcedureLaboratoryProcessExample"
    }
  }],
  "identifier" : [{
    "system" : "https://example.org/fhir/NamingSystem/laboratory-case",
    "value" : "CASE-1001"
  }],
  "status" : "completed",
  "category" : {
    "coding" : [{
      "system" : "http://terminology.hl7.org/CodeSystem/observation-category",
      "code" : "laboratory"
    }]
  },
  "code" : {
    "coding" : [{
      "system" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/CodeSystem/stockholm-genomic-study-type-cs",
      "code" : "wgs",
      "display" : "Whole Genome Sequencing"
    }]
  },
  "subject" : {
    "reference" : "Patient/StockholmGenomicPatientExample"
  }
}

```
