# Stockholm Genomic Study Analysis Procedure - Region Stockholm Genomic Data Repository FHIR Implementation Guide v0.1.0

## Resursprofil: Stockholm Genomic Study Analysis Procedure 

**Användningar:**

* Använd denna Profil: [Stockholm Genomic Submission Bundle](StructureDefinition-stockholm-genomic-bundle.md)
* Exempel för denna Profil: [Procedure/StockholmGenomicStudyAnalysisProcedureExample](Procedure-StockholmGenomicStudyAnalysisProcedureExample.md)
* CapabilityStatements som använder denna Profil: [GDR Capability Statement](CapabilityStatement-GDRCapabilityStatement.md)

Du kan också kontrollera [användningar i FHIR IG-statistiken](https://packages2.fhir.org/xig/resource/regionstockholm.gdr|current/StructureDefinition/StructureDefinition-stockholm-genomic-study-analysis-procedure.json)

### Formella vyer av profilinnehåll

 [Beskrivningsdifferentialer, ögonblicksbilder och andra representationer](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

*  [Tabell med nyckelelement](#tabs-key) 
*  [Differentialtabell](#tabs-diff) 
*  [Ögonblicksbildstabell](#tabs-snap) 
*  [Statistik/referenser](#tabs-summ) 
*  [Alla](#tabs-all) 

#### Terminologibindningar

#### Begränsningar

Denna struktur är härledd från [GenomicStudyAnalysis](http://hl7.org/fhir/uv/genomics-reporting/STU3/StructureDefinition-genomic-study-analysis.html) 

#### Terminologibindningar (differential)

#### Terminologibindningar

#### Begränsningar

Denna struktur är härledd från [GenomicStudyAnalysis](http://hl7.org/fhir/uv/genomics-reporting/STU3/StructureDefinition-genomic-study-analysis.html) 

 **Vy med nyckelelement** 

#### Terminologibindningar

#### Begränsningar

 **Differentialvy** 

Denna struktur är härledd från [GenomicStudyAnalysis](http://hl7.org/fhir/uv/genomics-reporting/STU3/StructureDefinition-genomic-study-analysis.html) 

#### Terminologibindningar (differential)

 **ÖgonblicksbildsvyView** 

#### Terminologibindningar

#### Begränsningar

Denna struktur är härledd från [GenomicStudyAnalysis](http://hl7.org/fhir/uv/genomics-reporting/STU3/StructureDefinition-genomic-study-analysis.html) 

 

Andra representationer av profilen: [CSV](../StructureDefinition-stockholm-genomic-study-analysis-procedure.csv), [Excel](../StructureDefinition-stockholm-genomic-study-analysis-procedure.xlsx), [Schematron](../StructureDefinition-stockholm-genomic-study-analysis-procedure.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "stockholm-genomic-study-analysis-procedure",
  "url" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-study-analysis-procedure",
  "version" : "0.1.0",
  "name" : "StockholmGenomicStudyAnalysisProcedure",
  "title" : "Stockholm Genomic Study Analysis Procedure",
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
  "description" : "GenomicStudyAnalysis profile that captures the analysis phase of a genomic case, including input files, output files, tools, and optional pedigree/region context.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "SE",
      "display" : "Sweden"
    }]
  }],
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
  "baseDefinition" : "http://hl7.org/fhir/uv/genomics-reporting/StructureDefinition/genomic-study-analysis",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "Procedure.extension:specimen",
      "path" : "Procedure.extension",
      "sliceName" : "specimen",
      "short" : "Specimen context for the analysis",
      "mustSupport" : true
    },
    {
      "id" : "Procedure.extension:regions",
      "path" : "Procedure.extension",
      "sliceName" : "regions",
      "mustSupport" : true
    },
    {
      "id" : "Procedure.extension:regions.extension:studied",
      "path" : "Procedure.extension.extension",
      "sliceName" : "studied"
    },
    {
      "id" : "Procedure.extension:regions.extension:studied.value[x]",
      "path" : "Procedure.extension.extension.value[x]",
      "slicing" : {
        "discriminator" : [{
          "type" : "type",
          "path" : "$this"
        }],
        "ordered" : false,
        "rules" : "open"
      }
    },
    {
      "id" : "Procedure.extension:regions.extension:studied.value[x]:valueReference",
      "path" : "Procedure.extension.extension.value[x]",
      "sliceName" : "valueReference",
      "min" : 0,
      "max" : "1",
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["http://hl7.org/fhir/uv/genomics-reporting/StructureDefinition/genomic-data-file"]
      }]
    },
    {
      "id" : "Procedure.extension:device",
      "path" : "Procedure.extension",
      "sliceName" : "device",
      "mustSupport" : true
    },
    {
      "id" : "Procedure.extension:device.extension:device",
      "path" : "Procedure.extension.extension",
      "sliceName" : "device"
    },
    {
      "id" : "Procedure.extension:device.extension:device.value[x]",
      "path" : "Procedure.extension.extension.value[x]",
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-device"]
      }]
    },
    {
      "id" : "Procedure.extension:input",
      "path" : "Procedure.extension",
      "sliceName" : "input",
      "short" : "Analysis input artifacts",
      "definition" : "Input files and related metadata used as analysis material for this genomic case.",
      "mustSupport" : true
    },
    {
      "id" : "Procedure.extension:input.extension:type",
      "path" : "Procedure.extension.extension",
      "sliceName" : "type"
    },
    {
      "id" : "Procedure.extension:input.extension:type.value[x]",
      "path" : "Procedure.extension.extension.value[x]",
      "binding" : {
        "strength" : "required",
        "valueSet" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/ValueSet/stockholm-genomic-study-data-format-vs"
      }
    },
    {
      "id" : "Procedure.extension:output",
      "path" : "Procedure.extension",
      "sliceName" : "output",
      "short" : "Analysis output artifacts",
      "definition" : "Output files and related metadata produced by the genomic analysis workflow.",
      "mustSupport" : true
    },
    {
      "id" : "Procedure.extension:output.extension:type",
      "path" : "Procedure.extension.extension",
      "sliceName" : "type"
    },
    {
      "id" : "Procedure.extension:output.extension:type.value[x]",
      "path" : "Procedure.extension.extension.value[x]",
      "binding" : {
        "strength" : "required",
        "valueSet" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/ValueSet/stockholm-genomic-study-data-format-vs"
      }
    },
    {
      "id" : "Procedure.extension:pedigree",
      "path" : "Procedure.extension",
      "sliceName" : "pedigree",
      "short" : "Optional pedigree document reference",
      "comment" : "Can be used to link to a pedigree document used as input for the analysis. The pedigree document should be represented as a GenomicDataFile resource. Can also be linked from the input element if preferred.",
      "min" : 0,
      "max" : "1",
      "type" : [{
        "code" : "Extension",
        "profile" : ["https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-analysis-extension-pedigree"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "Procedure.extension:analysis-pipeline",
      "path" : "Procedure.extension",
      "sliceName" : "analysis-pipeline",
      "short" : "Pipeline or software used for analysis",
      "min" : 0,
      "max" : "1",
      "type" : [{
        "code" : "Extension",
        "profile" : ["https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-study-analysis-extension-analysis-pipeline"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "Procedure.instantiatesCanonical",
      "path" : "Procedure.instantiatesCanonical",
      "max" : "0"
    },
    {
      "id" : "Procedure.instantiatesUri",
      "path" : "Procedure.instantiatesUri",
      "max" : "0"
    },
    {
      "id" : "Procedure.partOf",
      "path" : "Procedure.partOf",
      "short" : "Parent genomic study procedure",
      "definition" : "Links this analysis to the study-level procedure it belongs to.",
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
      "id" : "Procedure.subject",
      "path" : "Procedure.subject",
      "short" : "Proband/patient for the analysis",
      "comment" : "Should be used to point to the proband patient. Should be used to point to the patient resource in Stockholm demographic server if possible.",
      "requirements" : "A Genomic Study must be linked to a Patient resource. It must point to the same patient as the one linked from the Genomic Study procedure resource.",
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["http://hl7.org/fhir/StructureDefinition/Patient"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "Procedure.performed[x]",
      "path" : "Procedure.performed[x]",
      "short" : "When analysis was performed",
      "requirements" : "It must be possible to record and read when the procedure was performed. This can be done with either a dateTime or a Period depending on the use case and the level of detail available.",
      "mustSupport" : true
    },
    {
      "id" : "Procedure.performer.actor",
      "path" : "Procedure.performer.actor",
      "definition" : "The performer is the organization that is responsible for the procedure. In this case, the laboratory that performs the genomic analysis.",
      "requirements" : "The Genomic Study procedure must be linked to the organization that performed the analysis, typically a laboratory. This can be done with a reference to an Organization resource or with an identifier for the organization if a reference is not possible.",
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
      "definition" : "The organization the device or practitioner was acting on behalf of. Note that if this element is empty, the perfomer Genomic Study profile is used.",
      "comment" : "onBehalfOf should be used to point to the requester of the genomic analysis, as long as no structured referral is available. If there is a reference to a serviceRequest, then the requester should be described in the serviceRequest instead.",
      "requirements" : "The Genomic Study procedure should be linked to the organization that requested the analysis, typically another diagnostic unit. This can be done with a reference to an Organization resource or with an identifier for the organization if a reference is not possible.",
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
    }]
  }
}

```
