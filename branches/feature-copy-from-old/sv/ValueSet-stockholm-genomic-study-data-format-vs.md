# Stockholm Genomic Study Data Format ValueSet - Region Stockholm Genomic Data Repository FHIR Implementation Guide v0.1.0

## ValueSet: Stockholm Genomic Study Data Format ValueSet 

 **References** 

* [Genomic Study Analysis Extension Pedigree](StructureDefinition-stockholm-genomic-analysis-extension-pedigree.md)
* [Stockholm Genomic Study Analysis Procedure](StructureDefinition-stockholm-genomic-study-analysis-procedure.md)

### Logisk definition (CLD)

 

### Expansion

-------

 [Beskrivning av ovanstående tabell(er)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "stockholm-genomic-study-data-format-vs",
  "url" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/ValueSet/stockholm-genomic-study-data-format-vs",
  "version" : "0.1.0",
  "name" : "StockholmGenomicStudyDataFormatVS",
  "title" : "Stockholm Genomic Study Data Format ValueSet",
  "status" : "draft",
  "experimental" : false,
  "date" : "2026-12-22T11:24:06+00:00",
  "publisher" : "Region Stockholm",
  "contact" : [{
    "name" : "Region Stockholm",
    "telecom" : [{
      "system" : "url",
      "value" : "https://www.regionstockholm.se"
    }]
  }],
  "description" : "Extends the HL7 genomics-reporting genomic-study-data-format value set with Stockholm-specific codes.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "SE",
      "display" : "Sweden"
    }]
  }],
  "compose" : {
    "include" : [{
      "valueSet" : ["http://hl7.org/fhir/uv/genomics-reporting/ValueSet/genomic-study-data-format-vs"]
    },
    {
      "system" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/CodeSystem/stockholm-genomic-study-data-format-cs"
    }]
  }
}

```
