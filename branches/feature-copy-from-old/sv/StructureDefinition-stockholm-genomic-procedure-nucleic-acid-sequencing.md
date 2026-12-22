# Stockholm Nucleic Acid Sequencing - Region Stockholm Genomic Data Repository FHIR Implementation Guide v0.1.0

## Resursprofil: Stockholm Nucleic Acid Sequencing 

**Användningar:**

* Använd denna Profil: [Stockholm Genomic Submission Bundle](StructureDefinition-stockholm-genomic-bundle.md)
* Referera till denna Profil: [Stockholm Genomic Procedure Extension Nucleic Acid Sequencing](StructureDefinition-stockholm-genomic-procedure-extension-nucleic-acid-sequencing.md)
* Exempel för denna Profil: [Procedure/StockholmGenomicProcedureNucleicAcidSequencingExample](Procedure-StockholmGenomicProcedureNucleicAcidSequencingExample.md)
* CapabilityStatements som använder denna Profil: [GDR Capability Statement](CapabilityStatement-GDRCapabilityStatement.md)

Du kan också kontrollera [användningar i FHIR IG-statistiken](https://packages2.fhir.org/xig/resource/regionstockholm.gdr|current/StructureDefinition/StructureDefinition-stockholm-genomic-procedure-nucleic-acid-sequencing.json)

### Formella vyer av profilinnehåll

 [Beskrivningsdifferentialer, ögonblicksbilder och andra representationer](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

*  [Tabell med nyckelelement](#tabs-key) 
*  [Differentialtabell](#tabs-diff) 
*  [Ögonblicksbildstabell](#tabs-snap) 
*  [Statistik/referenser](#tabs-summ) 
*  [Alla](#tabs-all) 

#### Terminologibindningar

#### Begränsningar

Denna struktur är härledd från [Procedure](http://hl7.org/fhir/R4/procedure.html) 

#### Terminologibindningar (differential)

#### Terminologibindningar

#### Begränsningar

Denna struktur är härledd från [Procedure](http://hl7.org/fhir/R4/procedure.html) 

 **Vy med nyckelelement** 

#### Terminologibindningar

#### Begränsningar

 **Differentialvy** 

Denna struktur är härledd från [Procedure](http://hl7.org/fhir/R4/procedure.html) 

#### Terminologibindningar (differential)

 **ÖgonblicksbildsvyView** 

#### Terminologibindningar

#### Begränsningar

Denna struktur är härledd från [Procedure](http://hl7.org/fhir/R4/procedure.html) 

 

Andra representationer av profilen: [CSV](../StructureDefinition-stockholm-genomic-procedure-nucleic-acid-sequencing.csv), [Excel](../StructureDefinition-stockholm-genomic-procedure-nucleic-acid-sequencing.xlsx), [Schematron](../StructureDefinition-stockholm-genomic-procedure-nucleic-acid-sequencing.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "stockholm-genomic-procedure-nucleic-acid-sequencing",
  "url" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-procedure-nucleic-acid-sequencing",
  "version" : "0.1.0",
  "name" : "StockholmGenomicProcedureNucleicAcidSequencing",
  "title" : "Stockholm Nucleic Acid Sequencing",
  "status" : "draft",
  "date" : "2026-12-22T11:24:06+00:00",
  "publisher" : "Region Stockholm",
  "contact" : [{
    "name" : "Region Stockholm",
    "telecom" : [{
      "system" : "url",
      "value" : "https://www.regionstockholm.se"
    }]
  }],
  "description" : "Procedure profile for nucleic acid sequencing performed within the laboratory process of a genomic case, including platform/tool traceability and produced result file links.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "SE",
      "display" : "Sweden"
    }]
  }],
  "purpose" : "The purpose is to represent the Nucleic Acid Sequencing procedure, which is part of the laboratory process of the genomic study. It contains detailed information on what was performed, and which tools and platform were used during this procedure.",
  "fhirVersion" : "4.0.1",
  "mapping" : [{
    "identity" : "workflow",
    "uri" : "http://hl7.org/fhir/workflow",
    "name" : "Workflow Pattern"
  },
  {
    "identity" : "rim",
    "uri" : "http://hl7.org/v3",
    "name" : "RIM Mapping"
  },
  {
    "identity" : "w5",
    "uri" : "http://hl7.org/fhir/fivews",
    "name" : "FiveWs Pattern Mapping"
  },
  {
    "identity" : "v2",
    "uri" : "http://hl7.org/v2",
    "name" : "HL7 v2 Mapping"
  }],
  "kind" : "resource",
  "abstract" : false,
  "type" : "Procedure",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/Procedure",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "Procedure.extension",
      "path" : "Procedure.extension",
      "slicing" : {
        "discriminator" : [{
          "type" : "value",
          "path" : "url"
        }],
        "ordered" : false,
        "rules" : "open"
      }
    },
    {
      "id" : "Procedure.extension:nucleic-acid-sequencing-result",
      "path" : "Procedure.extension",
      "sliceName" : "nucleic-acid-sequencing-result",
      "short" : "References to sequencing result files",
      "definition" : "Links the sequencing procedure to generated data files represented as StockholmGenomicDataFile resources.",
      "min" : 0,
      "max" : "*",
      "type" : [{
        "code" : "Extension",
        "profile" : ["https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-nucleic-acid-sequencing-extension-result"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "Procedure.extension:nucleic-acid-sequencing-number-of-reads",
      "path" : "Procedure.extension",
      "sliceName" : "nucleic-acid-sequencing-number-of-reads",
      "short" : "Read count quality parameter",
      "definition" : "Quality parameter. The number of reads of each sequence in the genome.",
      "min" : 0,
      "max" : "1",
      "type" : [{
        "code" : "Extension",
        "profile" : ["https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-nas-number-of-reads"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "Procedure.extension:nucleic-acid-sequencing-read-cycle",
      "path" : "Procedure.extension",
      "sliceName" : "nucleic-acid-sequencing-read-cycle",
      "short" : "Read cycle and read type",
      "definition" : "Quality parameter with cycle count and read type (paired-end or single-end).",
      "min" : 0,
      "max" : "1",
      "type" : [{
        "code" : "Extension",
        "profile" : ["https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-nas-read-cycle"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "Procedure.extension:focus",
      "path" : "Procedure.extension",
      "sliceName" : "focus",
      "short" : "Specimen in focus for sequencing",
      "definition" : "focus is used to reference the specimen in focus of the procedure",
      "min" : 0,
      "max" : "*",
      "type" : [{
        "code" : "Extension",
        "profile" : ["https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-procedure-extension-focus"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "Procedure.partOf",
      "path" : "Procedure.partOf",
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["http://hl7.org/fhir/StructureDefinition/Procedure",
        "https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/Stockholm-genomic-study-procedure"]
      }]
    },
    {
      "id" : "Procedure.status",
      "path" : "Procedure.status",
      "comment" : "The following statuses can be used: in-progress, completed.",
      "mustSupport" : true,
      "binding" : {
        "strength" : "required",
        "valueSet" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/ValueSet/stockholm-genomic-procedure-status-vs"
      }
    },
    {
      "id" : "Procedure.category",
      "path" : "Procedure.category",
      "min" : 1
    },
    {
      "id" : "Procedure.category.coding",
      "path" : "Procedure.category.coding",
      "min" : 1,
      "max" : "1"
    },
    {
      "id" : "Procedure.category.coding.system",
      "path" : "Procedure.category.coding.system",
      "min" : 1,
      "fixedUri" : "http://snomed.info/sct"
    },
    {
      "id" : "Procedure.category.coding.code",
      "path" : "Procedure.category.coding.code",
      "min" : 1,
      "fixedCode" : "117040002"
    },
    {
      "id" : "Procedure.category.coding.display",
      "path" : "Procedure.category.coding.display",
      "min" : 1,
      "fixedString" : "Nucleic acid sequencing (procedure)"
    },
    {
      "id" : "Procedure.subject",
      "path" : "Procedure.subject",
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["http://hl7.org/fhir/StructureDefinition/Patient"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "Procedure.performer",
      "path" : "Procedure.performer",
      "min" : 1,
      "max" : "1"
    },
    {
      "id" : "Procedure.performer.actor",
      "path" : "Procedure.performer.actor",
      "definition" : "The performer is the organization that is responsible for the procedure. In this case, the laboratory that performs the Nucleic Acid Sequencing.",
      "requirements" : "The procedure must be linked to the organization that performed the Nucleic Acid Sequencing, typically a genomic laboratory. This can be done with a reference to an Organization resource or with an identifier for the organization if a reference is not possible.",
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["http://hl7.org/fhir/StructureDefinition/Organization"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "Procedure.performer.actor.type",
      "path" : "Procedure.performer.actor.type",
      "fixedUri" : "Organization"
    },
    {
      "id" : "Procedure.performer.actor.identifier",
      "path" : "Procedure.performer.actor.identifier",
      "comment" : "Identifier must be used when a reference to an organisation resource is not possible"
    },
    {
      "id" : "Procedure.performer.actor.identifier.system",
      "path" : "Procedure.performer.actor.identifier.system",
      "comment" : "Currently, a local system URL (e.g. http://gmck.se/clarity-lims) is used as the identifier for the laboratory. When HSA-ID/kombika is available, e.g. urn:oid:1.2.752.29.4.71 should be used.",
      "min" : 1
    },
    {
      "id" : "Procedure.performer.actor.identifier.value",
      "path" : "Procedure.performer.actor.identifier.value",
      "min" : 1
    },
    {
      "id" : "Procedure.performer.actor.display",
      "path" : "Procedure.performer.actor.display",
      "comment" : "Can be set automatically to the laboratory's organization when possible. Otherwise, it may be left blank."
    },
    {
      "id" : "Procedure.performer.onBehalfOf",
      "path" : "Procedure.performer.onBehalfOf",
      "definition" : "The organization the device or practitioner was acting on behalf of. Note that if this element is empty, the perfomer Nucleic Acid Sequencing profile is used.",
      "comment" : "onBehalfOf should be used to point to the requester of the Nucleic Acid Sequencing, as long as no structured referral is available. If there is a reference to a serviceRequest, then the requester should be described in the serviceRequest instead.",
      "requirements" : "The Nucleic Acid Sequencing procedure should be linked to the organization that requested the analysis, typically another diagnostic unit. This can be done with a reference to an Organization resource or with an identifier for the organization if a reference is not possible.",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Procedure.performer.onBehalfOf.type",
      "path" : "Procedure.performer.onBehalfOf.type",
      "fixedUri" : "Organization"
    },
    {
      "id" : "Procedure.performer.onBehalfOf.identifier",
      "path" : "Procedure.performer.onBehalfOf.identifier",
      "comment" : "Identifier must be used when a reference to an organisation resource is not possible"
    },
    {
      "id" : "Procedure.performer.onBehalfOf.identifier.system",
      "path" : "Procedure.performer.onBehalfOf.identifier.system",
      "comment" : "The requester is assigned a serial number (cust001 and upwards) which is specified as text. A system URL representing the requester should be used",
      "min" : 1
    },
    {
      "id" : "Procedure.performer.onBehalfOf.identifier.value",
      "path" : "Procedure.performer.onBehalfOf.identifier.value",
      "min" : 1
    },
    {
      "id" : "Procedure.performer.onBehalfOf.display",
      "path" : "Procedure.performer.onBehalfOf.display",
      "comment" : "Can be used if a display name of the requester organisation is available"
    },
    {
      "id" : "Procedure.usedReference",
      "path" : "Procedure.usedReference",
      "short" : "Sequencing platforms and tools used",
      "definition" : "References devices or software systems used to perform sequencing for this procedure.",
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-device"]
      }],
      "mustSupport" : true
    }]
  }
}

```
