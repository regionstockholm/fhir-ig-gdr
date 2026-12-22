# GDR Capability Statement - Region Stockholm Genomic Data Repository FHIR Implementation Guide v0.1.0

## CapabilityStatement: GDR Capability Statement 

 [Rå OpenAPI-Swagger-definitionsfil](../GDRCapabilityStatement.openapi.json) | [Ladda ner](../GDRCapabilityStatement.openapi.json) 



## Resource Content

```json
{
  "resourceType" : "CapabilityStatement",
  "id" : "GDRCapabilityStatement",
  "url" : "https://pub.regionstockholm.se/fhir/gdr/CapabilityStatement/GDRCapabilityStatement",
  "version" : "0.1.0",
  "name" : "GDRCapabilityStatement",
  "title" : "GDR Capability Statement",
  "status" : "draft",
  "experimental" : false,
  "date" : "2026-07-28",
  "publisher" : "Region Stockholm",
  "contact" : [{
    "name" : "Region Stockholm",
    "telecom" : [{
      "system" : "url",
      "value" : "https://www.regionstockholm.se"
    }]
  }],
  "description" : "Server capability statement for the Stockholm Genomic Data Repository (GDR).",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "SE",
      "display" : "Sweden"
    }]
  }],
  "kind" : "instance",
  "software" : {
    "name" : "Stockholm Genomic Data Repository",
    "version" : "0.0.1-alpha1"
  },
  "implementation" : {
    "description" : "Capability statement for the GDR FHIR server.",
    "url" : "https://pub.regionstockholm.se/fhir/gdr"
  },
  "fhirVersion" : "4.0.1",
  "format" : ["json", "xml"],
  "rest" : [{
    "mode" : "server",
    "documentation" : "The GDR server supports create, read, update and search interactions for genomic data resources.",
    "resource" : [{
      "type" : "Bundle",
      "supportedProfile" : ["https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-bundle"],
      "interaction" : [{
        "code" : "create"
      },
      {
        "code" : "read"
      },
      {
        "code" : "update"
      },
      {
        "code" : "search-type"
      }],
      "searchParam" : [{
        "name" : "identifier",
        "definition" : "http://hl7.org/fhir/SearchParameter/Bundle-identifier",
        "type" : "token"
      },
      {
        "name" : "type",
        "definition" : "http://hl7.org/fhir/SearchParameter/Bundle-type",
        "type" : "token"
      }]
    },
    {
      "type" : "Patient",
      "supportedProfile" : ["https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-patient"],
      "interaction" : [{
        "code" : "create"
      },
      {
        "code" : "read"
      },
      {
        "code" : "update"
      },
      {
        "code" : "search-type"
      }],
      "searchParam" : [{
        "name" : "identifier",
        "definition" : "http://hl7.org/fhir/SearchParameter/Patient-identifier",
        "type" : "token"
      },
      {
        "name" : "family",
        "definition" : "http://hl7.org/fhir/SearchParameter/individual-family",
        "type" : "string"
      },
      {
        "name" : "given",
        "definition" : "http://hl7.org/fhir/SearchParameter/individual-given",
        "type" : "string"
      },
      {
        "name" : "birthdate",
        "definition" : "http://hl7.org/fhir/SearchParameter/individual-birthdate",
        "type" : "date"
      }]
    },
    {
      "type" : "RelatedPerson",
      "supportedProfile" : ["https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-related-person"],
      "interaction" : [{
        "code" : "create"
      },
      {
        "code" : "read"
      },
      {
        "code" : "update"
      },
      {
        "code" : "search-type"
      }],
      "searchParam" : [{
        "name" : "identifier",
        "definition" : "http://hl7.org/fhir/SearchParameter/RelatedPerson-identifier",
        "type" : "token"
      },
      {
        "name" : "patient",
        "definition" : "http://hl7.org/fhir/SearchParameter/RelatedPerson-patient",
        "type" : "reference"
      },
      {
        "name" : "name",
        "definition" : "http://hl7.org/fhir/SearchParameter/RelatedPerson-name",
        "type" : "string"
      }]
    },
    {
      "type" : "Specimen",
      "supportedProfile" : ["https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-specimen"],
      "interaction" : [{
        "code" : "create"
      },
      {
        "code" : "read"
      },
      {
        "code" : "update"
      },
      {
        "code" : "search-type"
      }],
      "searchParam" : [{
        "name" : "subject",
        "definition" : "http://hl7.org/fhir/SearchParameter/Specimen-subject",
        "type" : "reference"
      },
      {
        "name" : "accession",
        "definition" : "http://hl7.org/fhir/SearchParameter/Specimen-accession",
        "type" : "token"
      },
      {
        "name" : "type",
        "definition" : "http://hl7.org/fhir/SearchParameter/Specimen-type",
        "type" : "token"
      },
      {
        "name" : "collected",
        "definition" : "http://hl7.org/fhir/SearchParameter/Specimen-collected",
        "type" : "date"
      }]
    },
    {
      "type" : "Procedure",
      "supportedProfile" : ["https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/Stockholm-genomic-study-procedure",
      "https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-procedure-laboratory-process",
      "https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-procedure-library-preparation",
      "https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-procedure-nucleic-acid-sequencing",
      "https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-study-analysis-procedure"],
      "interaction" : [{
        "code" : "create"
      },
      {
        "code" : "read"
      },
      {
        "code" : "update"
      },
      {
        "code" : "search-type"
      }],
      "searchParam" : [{
        "name" : "patient",
        "definition" : "http://hl7.org/fhir/SearchParameter/clinical-patient",
        "type" : "reference"
      },
      {
        "name" : "code",
        "definition" : "http://hl7.org/fhir/SearchParameter/clinical-code",
        "type" : "token"
      },
      {
        "name" : "date",
        "definition" : "http://hl7.org/fhir/SearchParameter/clinical-date",
        "type" : "date"
      },
      {
        "name" : "status",
        "definition" : "http://hl7.org/fhir/SearchParameter/Procedure-status",
        "type" : "token"
      },
      {
        "name" : "identifier",
        "definition" : "http://hl7.org/fhir/SearchParameter/clinical-identifier",
        "type" : "token"
      }]
    },
    {
      "type" : "DocumentReference",
      "supportedProfile" : ["https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-data-file"],
      "interaction" : [{
        "code" : "create"
      },
      {
        "code" : "read"
      },
      {
        "code" : "update"
      },
      {
        "code" : "search-type"
      }],
      "searchParam" : [{
        "name" : "patient",
        "definition" : "http://hl7.org/fhir/SearchParameter/clinical-patient",
        "type" : "reference"
      },
      {
        "name" : "type",
        "definition" : "http://hl7.org/fhir/SearchParameter/clinical-type",
        "type" : "token"
      },
      {
        "name" : "category",
        "definition" : "http://hl7.org/fhir/SearchParameter/DocumentReference-category",
        "type" : "token"
      },
      {
        "name" : "date",
        "definition" : "http://hl7.org/fhir/SearchParameter/clinical-date",
        "type" : "date"
      },
      {
        "name" : "identifier",
        "definition" : "http://hl7.org/fhir/SearchParameter/clinical-identifier",
        "type" : "token"
      },
      {
        "name" : "status",
        "definition" : "http://hl7.org/fhir/SearchParameter/DocumentReference-status",
        "type" : "token"
      }]
    },
    {
      "type" : "Device",
      "supportedProfile" : ["https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-device"],
      "interaction" : [{
        "code" : "create"
      },
      {
        "code" : "read"
      },
      {
        "code" : "update"
      },
      {
        "code" : "search-type"
      }],
      "searchParam" : [{
        "name" : "identifier",
        "definition" : "http://hl7.org/fhir/SearchParameter/Device-identifier",
        "type" : "token"
      },
      {
        "name" : "type",
        "definition" : "http://hl7.org/fhir/SearchParameter/Device-type",
        "type" : "token"
      },
      {
        "name" : "location",
        "definition" : "http://hl7.org/fhir/SearchParameter/Device-location",
        "type" : "reference"
      },
      {
        "name" : "organization",
        "definition" : "http://hl7.org/fhir/SearchParameter/Device-organization",
        "type" : "reference"
      }]
    }]
  }]
}

```
