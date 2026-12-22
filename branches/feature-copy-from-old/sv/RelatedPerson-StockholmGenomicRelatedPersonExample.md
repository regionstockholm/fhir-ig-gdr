# Stockholm Genomic Related Person example - Region Stockholm Genomic Data Repository FHIR Implementation Guide v0.1.0

## Exempel RelatedPerson: Stockholm Genomic Related Person example

Profil: [Stockholm Genomic Related Person](StructureDefinition-stockholm-genomic-related-person.md)

Anonymous Related Person - mother (urn:oid:1.2.3.4.7#RP-1001)

-------

| | |
| :--- | :--- |
| Patient: | [Anonym patient Female, Födelsedatum: 1985-01-01 ( urn:oid:1.2.3.4.5#P-1001)](Patient-StockholmGenomicPatientExample.md) |
| Relationship: | mother |



## Resource Content

```json
{
  "resourceType" : "RelatedPerson",
  "id" : "StockholmGenomicRelatedPersonExample",
  "meta" : {
    "profile" : ["https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-related-person"]
  },
  "identifier" : [{
    "system" : "urn:oid:1.2.3.4.7",
    "value" : "RP-1001"
  }],
  "patient" : {
    "reference" : "Patient/StockholmGenomicPatientExample"
  },
  "relationship" : [{
    "coding" : [{
      "system" : "http://terminology.hl7.org/CodeSystem/v3-RoleCode",
      "code" : "MTH",
      "display" : "mother"
    }]
  }]
}

```
