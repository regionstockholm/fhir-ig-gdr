# Stockholm Genomic Specimen example - Region Stockholm Genomic Data Repository FHIR Implementation Guide v0.1.0

## Exempel Specimen: Stockholm Genomic Specimen example

Profil: [Stockholm Genomic Specimen](StructureDefinition-stockholm-genomic-specimen.md)

**identifier**: Placer Identifier/SPEC-1001, Filler Identifier/LAB-2001

**subject**: [Anonym patient Female, Födelsedatum: 1985-01-01 ( urn:oid:1.2.3.4.5#P-1001)](Patient-StockholmGenomicPatientExample.md)



## Resource Content

```json
{
  "resourceType" : "Specimen",
  "id" : "StockholmGenomicSpecimenExample",
  "meta" : {
    "profile" : ["https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-specimen"]
  },
  "identifier" : [{
    "type" : {
      "coding" : [{
        "system" : "http://terminology.hl7.org/CodeSystem/v2-0203",
        "code" : "PLAC",
        "display" : "Placer Identifier"
      }]
    },
    "system" : "urn:oid:1.2.3.4.6",
    "value" : "SPEC-1001"
  },
  {
    "type" : {
      "coding" : [{
        "system" : "http://terminology.hl7.org/CodeSystem/v2-0203",
        "code" : "FILL",
        "display" : "Filler Identifier"
      }]
    },
    "system" : "urn:oid:1.2.3.4.6",
    "value" : "LAB-2001"
  }],
  "subject" : {
    "reference" : "Patient/StockholmGenomicPatientExample"
  }
}

```
