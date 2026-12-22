# Stockholm Genomic Procedure Status ValueSet - Region Stockholm Genomic Data Repository FHIR Implementation Guide v0.1.0

## ValueSet: Stockholm Genomic Procedure Status ValueSet 

 **References** 

* [Stockholm Genomic Study](StructureDefinition-Stockholm-genomic-study-procedure.md)
* [Stockholm Genomic ProcedureLaboratory Process](StructureDefinition-stockholm-genomic-procedure-laboratory-process.md)
* [Stockholm Genomic Library Preparation](StructureDefinition-stockholm-genomic-procedure-library-preparation.md)
* [Stockholm Nucleic Acid Sequencing](StructureDefinition-stockholm-genomic-procedure-nucleic-acid-sequencing.md)
* [Stockholm Genomic Study Analysis Procedure](StructureDefinition-stockholm-genomic-study-analysis-procedure.md)

### Logisk definition (CLD)

 

### Expansion

-------

 [Beskrivning av ovanstående tabell(er)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "stockholm-genomic-procedure-status-vs",
  "url" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/ValueSet/stockholm-genomic-procedure-status-vs",
  "version" : "0.1.0",
  "name" : "StockholmGenomicProcedureStatusVS",
  "title" : "Stockholm Genomic Procedure Status ValueSet",
  "status" : "active",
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
  "description" : "Begränsar status till endast 'completed' och 'in-progress' för Stockholm Genomic Procedure.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "SE",
      "display" : "Sweden"
    }]
  }],
  "compose" : {
    "include" : [{
      "system" : "http://hl7.org/fhir/event-status",
      "version" : "4.0.1",
      "concept" : [{
        "code" : "completed"
      },
      {
        "code" : "in-progress"
      }]
    }]
  }
}

```
