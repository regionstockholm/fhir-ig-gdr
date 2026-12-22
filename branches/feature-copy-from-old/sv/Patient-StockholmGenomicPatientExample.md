# Stockholm Genomic Patient example - Region Stockholm Genomic Data Repository FHIR Implementation Guide v0.1.0

## Exempel Patient: Stockholm Genomic Patient example

Profil: [Stockholm Genomic Patient](StructureDefinition-stockholm-genomic-patient.md)

Anonym patient Female, Födelsedatum: 1985-01-01 ( urn:oid:1.2.3.4.5#P-1001)

-------



## Resource Content

```json
{
  "resourceType" : "Patient",
  "id" : "StockholmGenomicPatientExample",
  "meta" : {
    "profile" : ["https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-patient"]
  },
  "identifier" : [{
    "system" : "urn:oid:1.2.3.4.5",
    "value" : "P-1001"
  }],
  "gender" : "female",
  "birthDate" : "1985-01-01"
}

```
