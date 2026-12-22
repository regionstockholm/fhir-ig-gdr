# Stockholm Genomic Study Analysis example - Region Stockholm Genomic Data Repository FHIR Implementation Guide v0.1.0

## Exempel Procedure: Stockholm Genomic Study Analysis example

Profil: [Stockholm Genomic Study Analysis Procedure](StructureDefinition-stockholm-genomic-study-analysis-procedure.md)

**Stockholm Genomic Study Analysis Extension Analysis Pipeline**: [Device: extension = urn:placeholder:device-documentation:bioinformatics-pipeline; identifier = UUID:1b6b25f0-1a1f-4b66-9c3e-9df2a9c6d0a1; status = active; manufacturer = Laboratory - Bioinformatics; serialNumber = BIOINF-PIPELINE-0001; type = Bioinformatic pipeline](Device-BioinformaticsPipelineDevice-Example.md)

**status**: Completed

**category**: Laboratory

**subject**: [Anonym patient Female, Födelsedatum: 1985-01-01 ( urn:oid:1.2.3.4.5#P-1001)](Patient-StockholmGenomicPatientExample.md)



## Resource Content

```json
{
  "resourceType" : "Procedure",
  "id" : "StockholmGenomicStudyAnalysisProcedureExample",
  "meta" : {
    "profile" : ["https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-study-analysis-procedure"]
  },
  "extension" : [{
    "url" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-study-analysis-extension-analysis-pipeline",
    "valueReference" : {
      "reference" : "Device/BioinformaticsPipelineDevice-Example"
    }
  }],
  "status" : "completed",
  "category" : {
    "coding" : [{
      "system" : "http://terminology.hl7.org/CodeSystem/observation-category",
      "code" : "laboratory"
    }]
  },
  "subject" : {
    "reference" : "Patient/StockholmGenomicPatientExample"
  }
}

```
