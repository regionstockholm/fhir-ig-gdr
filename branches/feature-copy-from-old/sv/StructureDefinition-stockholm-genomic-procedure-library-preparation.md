# Stockholm Genomic Library Preparation - Region Stockholm Genomic Data Repository FHIR Implementation Guide v0.1.0

## Resursprofil: Stockholm Genomic Library Preparation 

**Användningar:**

* Använd denna Profil: [Stockholm Genomic Submission Bundle](StructureDefinition-stockholm-genomic-bundle.md)
* Referera till denna Profil: [Stockholm Genomic Procedure Extension Library Preparation](StructureDefinition-StockholmGenomicProcedureExtensionLibraryPreparation.md)
* Exempel för denna Profil: [Procedure/StockholmGenomicProcedureLibraryPreparationExample](Procedure-StockholmGenomicProcedureLibraryPreparationExample.md)
* CapabilityStatements som använder denna Profil: [GDR Capability Statement](CapabilityStatement-GDRCapabilityStatement.md)

Du kan också kontrollera [användningar i FHIR IG-statistiken](https://packages2.fhir.org/xig/resource/regionstockholm.gdr|current/StructureDefinition/StructureDefinition-stockholm-genomic-procedure-library-preparation.json)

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

 

Andra representationer av profilen: [CSV](../StructureDefinition-stockholm-genomic-procedure-library-preparation.csv), [Excel](../StructureDefinition-stockholm-genomic-procedure-library-preparation.xlsx), [Schematron](../StructureDefinition-stockholm-genomic-procedure-library-preparation.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "stockholm-genomic-procedure-library-preparation",
  "url" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-procedure-library-preparation",
  "version" : "0.1.0",
  "name" : "StockholmGenomicProcedureLibraryPreparation",
  "title" : "Stockholm Genomic Library Preparation",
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
  "description" : "Procedure profile for library preparation performed as part of genomic laboratory workflow. It captures preparation details and links to specimen and devices used in this step.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "SE",
      "display" : "Sweden"
    }]
  }],
  "purpose" : "The purpose is to represent the library preparation procedure, which is part of the laboratory process of the genomic study. It contains details on what was performed on the sample/specimen during this procedure.",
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
      "id" : "Procedure.extension:panel-name",
      "path" : "Procedure.extension",
      "sliceName" : "panel-name",
      "short" : "Name of panel used during preparation",
      "definition" : "The name of the panel used during the library preperation",
      "min" : 0,
      "max" : "*",
      "type" : [{
        "code" : "Extension",
        "profile" : ["https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-library-preparation-extension-panel-name"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "Procedure.extension:focus",
      "path" : "Procedure.extension",
      "sliceName" : "focus",
      "short" : "Specimen in focus for library preparation",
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
      "short" : "Parent laboratory or study procedure",
      "definition" : "Links this library preparation step to the larger laboratory process or study-level procedure.",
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
      "id" : "Procedure.category.coding",
      "path" : "Procedure.category.coding",
      "mustSupport" : true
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
      "fixedCode" : "56245008"
    },
    {
      "id" : "Procedure.category.coding.display",
      "path" : "Procedure.category.coding.display",
      "min" : 1,
      "fixedString" : "Specimen preparation (procedure)"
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
      "definition" : "The performer is the organization that is responsible for the procedure. In this case, the laboratory that performs the library preparation.",
      "requirements" : "The procedure must be linked to the organization that performed the analysis, typically a laboratory. This can be done with a reference to an Organization resource or with an identifier for the organization if a reference is not possible.",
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
      "definition" : "The organization the device or practitioner was acting on behalf of. Note that if this element is empty, the perfomer of the laboratory process is used.",
      "comment" : "onBehalfOf should be used to point to the requester of the library preparation, as long as no structured referral is available. If there is a reference to a serviceRequest, then the requester should be described in the serviceRequest instead.",
      "requirements" : "The procedure should be linked to the organization that requested the analysis, typically another diagnostic unit. This can be done with a reference to an Organization resource or with an identifier for the organization if a reference is not possible.",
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
      "short" : "Devices used during preparation",
      "definition" : "References devices and software used when performing library preparation.",
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-device"]
      }],
      "mustSupport" : true
    }]
  }
}

```
