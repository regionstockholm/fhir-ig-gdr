# Stockholm Genomic Submission Bundle - Region Stockholm Genomic Data Repository FHIR Implementation Guide v0.1.0

## Resursprofil: Stockholm Genomic Submission Bundle 

**Användningar:**

* Exempel för denna Profil: [Bundle/StockholmGenomicBundleExample](Bundle-StockholmGenomicBundleExample.md)
* CapabilityStatements som använder denna Profil: [GDR Capability Statement](CapabilityStatement-GDRCapabilityStatement.md)

Du kan också kontrollera [användningar i FHIR IG-statistiken](https://packages2.fhir.org/xig/resource/regionstockholm.gdr|current/StructureDefinition/StructureDefinition-stockholm-genomic-bundle.json)

### Formella vyer av profilinnehåll

 [Beskrivningsdifferentialer, ögonblicksbilder och andra representationer](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

*  [Tabell med nyckelelement](#tabs-key) 
*  [Differentialtabell](#tabs-diff) 
*  [Ögonblicksbildstabell](#tabs-snap) 
*  [Statistik/referenser](#tabs-summ) 
*  [Alla](#tabs-all) 

#### Terminologibindningar

#### Begränsningar

Denna struktur är härledd från [Bundle](http://hl7.org/fhir/R4/bundle.html) 

#### Terminologibindningar

#### Begränsningar

Denna struktur är härledd från [Bundle](http://hl7.org/fhir/R4/bundle.html) 

 **Vy med nyckelelement** 

#### Terminologibindningar

#### Begränsningar

 **Differentialvy** 

Denna struktur är härledd från [Bundle](http://hl7.org/fhir/R4/bundle.html) 

 **ÖgonblicksbildsvyView** 

#### Terminologibindningar

#### Begränsningar

Denna struktur är härledd från [Bundle](http://hl7.org/fhir/R4/bundle.html) 

 

Andra representationer av profilen: [CSV](../StructureDefinition-stockholm-genomic-bundle.csv), [Excel](../StructureDefinition-stockholm-genomic-bundle.xlsx), [Schematron](../StructureDefinition-stockholm-genomic-bundle.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "stockholm-genomic-bundle",
  "url" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-bundle",
  "version" : "0.1.0",
  "name" : "StockholmGenomicBundle",
  "title" : "Stockholm Genomic Submission Bundle",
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
  "description" : "Transaction bundle used to submit a coherent genomic case to GDR in a single atomic request. Each entry represents one resource in the same genomic case, and internal references are established using temporary fullUrl values (for example urn:uuid:...) before the server assigns final resource IDs. The bundle is processed as a single atomic transaction, so all included resources are created or updated together according to the per-entry request.method and request.url.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "SE",
      "display" : "Sweden"
    }]
  }],
  "purpose" : "Support atomic submission of related genomic resources for one case, including patient, specimen, procedures, device references, related persons, and data file metadata.",
  "fhirVersion" : "4.0.1",
  "mapping" : [{
    "identity" : "v2",
    "uri" : "http://hl7.org/v2",
    "name" : "HL7 v2 Mapping"
  },
  {
    "identity" : "rim",
    "uri" : "http://hl7.org/v3",
    "name" : "RIM Mapping"
  },
  {
    "identity" : "cda",
    "uri" : "http://hl7.org/v3/cda",
    "name" : "CDA (R2)"
  },
  {
    "identity" : "w5",
    "uri" : "http://hl7.org/fhir/fivews",
    "name" : "FiveWs Pattern Mapping"
  }],
  "kind" : "resource",
  "abstract" : false,
  "type" : "Bundle",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/Bundle",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "Bundle",
      "path" : "Bundle"
    },
    {
      "id" : "Bundle.type",
      "path" : "Bundle.type",
      "short" : "Atomic genomic case submission bundle type",
      "definition" : "The bundle type is fixed to transaction so all included resources for one genomic case are processed atomically.",
      "fixedCode" : "transaction"
    },
    {
      "id" : "Bundle.entry",
      "path" : "Bundle.entry",
      "slicing" : {
        "discriminator" : [{
          "type" : "profile",
          "path" : "resource"
        }],
        "description" : "Entries are sliced by the profile of the contained resource.",
        "rules" : "open"
      },
      "short" : "Entries that together describe one genomic case",
      "definition" : "Each entry contributes one resource in the submitted genomic case and is required for coherent case ingestion in GDR.",
      "min" : 7,
      "mustSupport" : true
    },
    {
      "id" : "Bundle.entry.fullUrl",
      "path" : "Bundle.entry.fullUrl",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Bundle.entry.resource",
      "path" : "Bundle.entry.resource",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Bundle.entry.request",
      "path" : "Bundle.entry.request",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Bundle.entry.request.method",
      "path" : "Bundle.entry.request.method",
      "mustSupport" : true
    },
    {
      "id" : "Bundle.entry.request.url",
      "path" : "Bundle.entry.request.url",
      "short" : "Target relative URL for transaction processing",
      "definition" : "Entry request URL identifies the endpoint path for create/update processing of that resource in the transaction bundle.",
      "mustSupport" : true
    },
    {
      "id" : "Bundle.entry:stockholmGenomicStudyProcedure",
      "path" : "Bundle.entry",
      "sliceName" : "stockholmGenomicStudyProcedure",
      "min" : 1,
      "max" : "1"
    },
    {
      "id" : "Bundle.entry:stockholmGenomicStudyProcedure.fullUrl",
      "path" : "Bundle.entry.fullUrl",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Bundle.entry:stockholmGenomicStudyProcedure.resource",
      "path" : "Bundle.entry.resource",
      "min" : 1,
      "type" : [{
        "code" : "Procedure",
        "profile" : ["https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/Stockholm-genomic-study-procedure"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "Bundle.entry:stockholmGenomicStudyProcedure.request",
      "path" : "Bundle.entry.request",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Bundle.entry:stockholmGenomicStudyProcedure.request.method",
      "path" : "Bundle.entry.request.method",
      "mustSupport" : true
    },
    {
      "id" : "Bundle.entry:stockholmGenomicStudyProcedure.request.url",
      "path" : "Bundle.entry.request.url",
      "mustSupport" : true
    },
    {
      "id" : "Bundle.entry:stockholmGenomicPatient",
      "path" : "Bundle.entry",
      "sliceName" : "stockholmGenomicPatient",
      "min" : 1,
      "max" : "1"
    },
    {
      "id" : "Bundle.entry:stockholmGenomicPatient.fullUrl",
      "path" : "Bundle.entry.fullUrl",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Bundle.entry:stockholmGenomicPatient.resource",
      "path" : "Bundle.entry.resource",
      "min" : 1,
      "type" : [{
        "code" : "Patient",
        "profile" : ["https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-patient"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "Bundle.entry:stockholmGenomicPatient.request",
      "path" : "Bundle.entry.request",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Bundle.entry:stockholmGenomicPatient.request.method",
      "path" : "Bundle.entry.request.method",
      "mustSupport" : true
    },
    {
      "id" : "Bundle.entry:stockholmGenomicPatient.request.url",
      "path" : "Bundle.entry.request.url",
      "mustSupport" : true
    },
    {
      "id" : "Bundle.entry:stockholmGenomicSpecimen",
      "path" : "Bundle.entry",
      "sliceName" : "stockholmGenomicSpecimen",
      "min" : 1,
      "max" : "1"
    },
    {
      "id" : "Bundle.entry:stockholmGenomicSpecimen.fullUrl",
      "path" : "Bundle.entry.fullUrl",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Bundle.entry:stockholmGenomicSpecimen.resource",
      "path" : "Bundle.entry.resource",
      "min" : 1,
      "type" : [{
        "code" : "Specimen",
        "profile" : ["https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-specimen"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "Bundle.entry:stockholmGenomicSpecimen.request",
      "path" : "Bundle.entry.request",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Bundle.entry:stockholmGenomicSpecimen.request.method",
      "path" : "Bundle.entry.request.method",
      "mustSupport" : true
    },
    {
      "id" : "Bundle.entry:stockholmGenomicSpecimen.request.url",
      "path" : "Bundle.entry.request.url",
      "mustSupport" : true
    },
    {
      "id" : "Bundle.entry:stockholmGenomicProcedureLaboratoryProcess",
      "path" : "Bundle.entry",
      "sliceName" : "stockholmGenomicProcedureLaboratoryProcess",
      "min" : 1,
      "max" : "*"
    },
    {
      "id" : "Bundle.entry:stockholmGenomicProcedureLaboratoryProcess.fullUrl",
      "path" : "Bundle.entry.fullUrl",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Bundle.entry:stockholmGenomicProcedureLaboratoryProcess.resource",
      "path" : "Bundle.entry.resource",
      "min" : 1,
      "type" : [{
        "code" : "Procedure",
        "profile" : ["https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-procedure-laboratory-process"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "Bundle.entry:stockholmGenomicProcedureLaboratoryProcess.request",
      "path" : "Bundle.entry.request",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Bundle.entry:stockholmGenomicProcedureLaboratoryProcess.request.method",
      "path" : "Bundle.entry.request.method",
      "mustSupport" : true
    },
    {
      "id" : "Bundle.entry:stockholmGenomicProcedureLaboratoryProcess.request.url",
      "path" : "Bundle.entry.request.url",
      "mustSupport" : true
    },
    {
      "id" : "Bundle.entry:stockholmGenomicProcedureLibraryPreparation",
      "path" : "Bundle.entry",
      "sliceName" : "stockholmGenomicProcedureLibraryPreparation",
      "min" : 1,
      "max" : "*"
    },
    {
      "id" : "Bundle.entry:stockholmGenomicProcedureLibraryPreparation.fullUrl",
      "path" : "Bundle.entry.fullUrl",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Bundle.entry:stockholmGenomicProcedureLibraryPreparation.resource",
      "path" : "Bundle.entry.resource",
      "min" : 1,
      "type" : [{
        "code" : "Procedure",
        "profile" : ["https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-procedure-library-preparation"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "Bundle.entry:stockholmGenomicProcedureLibraryPreparation.request",
      "path" : "Bundle.entry.request",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Bundle.entry:stockholmGenomicProcedureLibraryPreparation.request.method",
      "path" : "Bundle.entry.request.method",
      "mustSupport" : true
    },
    {
      "id" : "Bundle.entry:stockholmGenomicProcedureLibraryPreparation.request.url",
      "path" : "Bundle.entry.request.url",
      "mustSupport" : true
    },
    {
      "id" : "Bundle.entry:stockholmGenomicProcedureNucleicAcidSequencing",
      "path" : "Bundle.entry",
      "sliceName" : "stockholmGenomicProcedureNucleicAcidSequencing",
      "min" : 1,
      "max" : "*"
    },
    {
      "id" : "Bundle.entry:stockholmGenomicProcedureNucleicAcidSequencing.fullUrl",
      "path" : "Bundle.entry.fullUrl",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Bundle.entry:stockholmGenomicProcedureNucleicAcidSequencing.resource",
      "path" : "Bundle.entry.resource",
      "min" : 1,
      "type" : [{
        "code" : "Procedure",
        "profile" : ["https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-procedure-nucleic-acid-sequencing"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "Bundle.entry:stockholmGenomicProcedureNucleicAcidSequencing.request",
      "path" : "Bundle.entry.request",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Bundle.entry:stockholmGenomicProcedureNucleicAcidSequencing.request.method",
      "path" : "Bundle.entry.request.method",
      "mustSupport" : true
    },
    {
      "id" : "Bundle.entry:stockholmGenomicProcedureNucleicAcidSequencing.request.url",
      "path" : "Bundle.entry.request.url",
      "mustSupport" : true
    },
    {
      "id" : "Bundle.entry:stockholmGenomicStudyAnalysisProcedure",
      "path" : "Bundle.entry",
      "sliceName" : "stockholmGenomicStudyAnalysisProcedure",
      "min" : 1,
      "max" : "1"
    },
    {
      "id" : "Bundle.entry:stockholmGenomicStudyAnalysisProcedure.fullUrl",
      "path" : "Bundle.entry.fullUrl",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Bundle.entry:stockholmGenomicStudyAnalysisProcedure.resource",
      "path" : "Bundle.entry.resource",
      "min" : 1,
      "type" : [{
        "code" : "Procedure",
        "profile" : ["https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-study-analysis-procedure"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "Bundle.entry:stockholmGenomicStudyAnalysisProcedure.request",
      "path" : "Bundle.entry.request",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Bundle.entry:stockholmGenomicStudyAnalysisProcedure.request.method",
      "path" : "Bundle.entry.request.method",
      "mustSupport" : true
    },
    {
      "id" : "Bundle.entry:stockholmGenomicStudyAnalysisProcedure.request.url",
      "path" : "Bundle.entry.request.url",
      "mustSupport" : true
    },
    {
      "id" : "Bundle.entry:stockholmGenomicDataFile",
      "path" : "Bundle.entry",
      "sliceName" : "stockholmGenomicDataFile",
      "min" : 0,
      "max" : "*"
    },
    {
      "id" : "Bundle.entry:stockholmGenomicDataFile.fullUrl",
      "path" : "Bundle.entry.fullUrl",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Bundle.entry:stockholmGenomicDataFile.resource",
      "path" : "Bundle.entry.resource",
      "min" : 1,
      "type" : [{
        "code" : "DocumentReference",
        "profile" : ["https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-data-file"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "Bundle.entry:stockholmGenomicDataFile.request",
      "path" : "Bundle.entry.request",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Bundle.entry:stockholmGenomicDataFile.request.method",
      "path" : "Bundle.entry.request.method",
      "mustSupport" : true
    },
    {
      "id" : "Bundle.entry:stockholmGenomicDataFile.request.url",
      "path" : "Bundle.entry.request.url",
      "mustSupport" : true
    },
    {
      "id" : "Bundle.entry:stockholmGenomicDevice",
      "path" : "Bundle.entry",
      "sliceName" : "stockholmGenomicDevice",
      "min" : 0,
      "max" : "*"
    },
    {
      "id" : "Bundle.entry:stockholmGenomicDevice.fullUrl",
      "path" : "Bundle.entry.fullUrl",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Bundle.entry:stockholmGenomicDevice.resource",
      "path" : "Bundle.entry.resource",
      "min" : 1,
      "type" : [{
        "code" : "Device",
        "profile" : ["https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-device"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "Bundle.entry:stockholmGenomicDevice.request",
      "path" : "Bundle.entry.request",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Bundle.entry:stockholmGenomicDevice.request.method",
      "path" : "Bundle.entry.request.method",
      "mustSupport" : true
    },
    {
      "id" : "Bundle.entry:stockholmGenomicDevice.request.url",
      "path" : "Bundle.entry.request.url",
      "mustSupport" : true
    },
    {
      "id" : "Bundle.entry:stockholmGenomicRelatedPerson",
      "path" : "Bundle.entry",
      "sliceName" : "stockholmGenomicRelatedPerson",
      "min" : 0,
      "max" : "*"
    },
    {
      "id" : "Bundle.entry:stockholmGenomicRelatedPerson.fullUrl",
      "path" : "Bundle.entry.fullUrl",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Bundle.entry:stockholmGenomicRelatedPerson.resource",
      "path" : "Bundle.entry.resource",
      "min" : 1,
      "type" : [{
        "code" : "RelatedPerson",
        "profile" : ["https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-related-person"]
      }],
      "mustSupport" : true
    },
    {
      "id" : "Bundle.entry:stockholmGenomicRelatedPerson.request",
      "path" : "Bundle.entry.request",
      "min" : 1,
      "mustSupport" : true
    },
    {
      "id" : "Bundle.entry:stockholmGenomicRelatedPerson.request.method",
      "path" : "Bundle.entry.request.method",
      "mustSupport" : true
    },
    {
      "id" : "Bundle.entry:stockholmGenomicRelatedPerson.request.url",
      "path" : "Bundle.entry.request.url",
      "mustSupport" : true
    }]
  }
}

```
