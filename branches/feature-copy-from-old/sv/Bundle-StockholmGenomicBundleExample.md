# Stockholm Genomic Submission Bundle example - Region Stockholm Genomic Data Repository FHIR Implementation Guide v0.1.0

## Exempel Bundle: Stockholm Genomic Submission Bundle example



## Resource Content

```json
{
  "resourceType" : "Bundle",
  "id" : "StockholmGenomicBundleExample",
  "meta" : {
    "profile" : ["https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-bundle"]
  },
  "type" : "transaction",
  "entry" : [{
    "fullUrl" : "https://example.org/fhir/Patient/StockholmGenomicPatientExample",
    "resource" : {
      "resourceType" : "Patient",
      "id" : "StockholmGenomicPatientExample",
      "meta" : {
        "profile" : ["https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-patient"]
      },
      "text" : {
        "status" : "generated",
        "div" : "<div xmlns=\"http://www.w3.org/1999/xhtml\"><a name=\"Patient_StockholmGenomicPatientExample\"> </a><p class=\"res-header-id\"><b>Genererad berättande text: Patient StockholmGenomicPatientExample</b></p><a name=\"StockholmGenomicPatientExample\"> </a><a name=\"hcStockholmGenomicPatientExample\"> </a><div style=\"display: inline-block; background-color: #fbffeb; padding: 6px; margin: 4px; border: 1px solid #8da1b4; border-radius: 5px; line-height: 60%\"><p style=\"margin-bottom: 0px\"/><p style=\"margin-bottom: 0px\">Profil: <a href=\"StructureDefinition-stockholm-genomic-patient.html\">Stockholm Genomic Patient</a></p></div><p style=\"border: 1px #661aff solid; background-color: #e6e6ff; padding: 10px;\">Anonym patient Female, Födelsedatum: 1985-01-01 ( urn:oid:1.2.3.4.5#P-1001)</p><hr/></div>"
      },
      "identifier" : [{
        "system" : "urn:oid:1.2.3.4.5",
        "value" : "P-1001"
      }],
      "gender" : "female",
      "birthDate" : "1985-01-01"
    },
    "request" : {
      "method" : "POST",
      "url" : "Patient"
    }
  },
  {
    "fullUrl" : "https://example.org/fhir/Specimen/StockholmGenomicSpecimenExample",
    "resource" : {
      "resourceType" : "Specimen",
      "id" : "StockholmGenomicSpecimenExample",
      "meta" : {
        "profile" : ["https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-specimen"]
      },
      "text" : {
        "status" : "generated",
        "div" : "<div xmlns=\"http://www.w3.org/1999/xhtml\"><a name=\"Specimen_StockholmGenomicSpecimenExample\"> </a><p class=\"res-header-id\"><b>Genererad berättande text: Specimen StockholmGenomicSpecimenExample</b></p><a name=\"StockholmGenomicSpecimenExample\"> </a><a name=\"hcStockholmGenomicSpecimenExample\"> </a><div style=\"display: inline-block; background-color: #fbffeb; padding: 6px; margin: 4px; border: 1px solid #8da1b4; border-radius: 5px; line-height: 60%\"><p style=\"margin-bottom: 0px\"/><p style=\"margin-bottom: 0px\">Profil: <a href=\"StructureDefinition-stockholm-genomic-specimen.html\">Stockholm Genomic Specimen</a></p></div><p><b>identifier</b>: Placer Identifier/SPEC-1001, Filler Identifier/LAB-2001</p><p><b>subject</b>: <a href=\"Patient-StockholmGenomicPatientExample.html\">Anonym patient Female, Födelsedatum: 1985-01-01 ( urn:oid:1.2.3.4.5#P-1001)</a></p></div>"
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
    },
    "request" : {
      "method" : "POST",
      "url" : "Specimen"
    }
  },
  {
    "fullUrl" : "https://example.org/fhir/Procedure/StockholmGenomicStudyProcedureExample",
    "resource" : {
      "resourceType" : "Procedure",
      "id" : "StockholmGenomicStudyProcedureExample",
      "meta" : {
        "profile" : ["https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/Stockholm-genomic-study-procedure"]
      },
      "text" : {
        "status" : "extensions",
        "div" : "<div xmlns=\"http://www.w3.org/1999/xhtml\"><a name=\"Procedure_StockholmGenomicStudyProcedureExample\"> </a><p class=\"res-header-id\"><b>Genererad berättande text: Procedure StockholmGenomicStudyProcedureExample</b></p><a name=\"StockholmGenomicStudyProcedureExample\"> </a><a name=\"hcStockholmGenomicStudyProcedureExample\"> </a><div style=\"display: inline-block; background-color: #fbffeb; padding: 6px; margin: 4px; border: 1px solid #8da1b4; border-radius: 5px; line-height: 60%\"><p style=\"margin-bottom: 0px\"/><p style=\"margin-bottom: 0px\">Profil: <a href=\"StructureDefinition-Stockholm-genomic-study-procedure.html\">Stockholm Genomic Study</a></p></div><p><b>Stockholm Genomic Procedure Extension Laboratory Process</b>: <a href=\"Procedure-StockholmGenomicProcedureLaboratoryProcessExample.html\">Procedure Laboratory procedure (procedure)</a></p><p><b>identifier</b>: <code>https://example.org/fhir/NamingSystem/laboratory-case</code>/CASE-1001</p><p><b>status</b>: Completed</p><p><b>category</b>: <span title=\"Koder:{http://terminology.hl7.org/CodeSystem/observation-category laboratory}\">Laboratory</span></p><p><b>code</b>: <span title=\"Koder:{https://pub.regionstockholm.se/fhir/implementationguide/gdr/CodeSystem/stockholm-genomic-study-type-cs wgs}\">Whole Genome Sequencing</span></p><p><b>subject</b>: <a href=\"Patient-StockholmGenomicPatientExample.html\">Anonym patient Female, Födelsedatum: 1985-01-01 ( urn:oid:1.2.3.4.5#P-1001)</a></p></div>"
      },
      "extension" : [{
        "url" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-procedure-extension-laboratory-process",
        "valueReference" : {
          "reference" : "Procedure/StockholmGenomicProcedureLaboratoryProcessExample"
        }
      }],
      "identifier" : [{
        "system" : "https://example.org/fhir/NamingSystem/laboratory-case",
        "value" : "CASE-1001"
      }],
      "status" : "completed",
      "category" : {
        "coding" : [{
          "system" : "http://terminology.hl7.org/CodeSystem/observation-category",
          "code" : "laboratory"
        }]
      },
      "code" : {
        "coding" : [{
          "system" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/CodeSystem/stockholm-genomic-study-type-cs",
          "code" : "wgs",
          "display" : "Whole Genome Sequencing"
        }]
      },
      "subject" : {
        "reference" : "Patient/StockholmGenomicPatientExample"
      }
    },
    "request" : {
      "method" : "POST",
      "url" : "Procedure"
    }
  },
  {
    "fullUrl" : "https://example.org/fhir/Procedure/StockholmGenomicProcedureLaboratoryProcessExample",
    "resource" : {
      "resourceType" : "Procedure",
      "id" : "StockholmGenomicProcedureLaboratoryProcessExample",
      "meta" : {
        "profile" : ["https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-procedure-laboratory-process"]
      },
      "text" : {
        "status" : "extensions",
        "div" : "<div xmlns=\"http://www.w3.org/1999/xhtml\"><a name=\"Procedure_StockholmGenomicProcedureLaboratoryProcessExample\"> </a><p class=\"res-header-id\"><b>Genererad berättande text: Procedure StockholmGenomicProcedureLaboratoryProcessExample</b></p><a name=\"StockholmGenomicProcedureLaboratoryProcessExample\"> </a><a name=\"hcStockholmGenomicProcedureLaboratoryProcessExample\"> </a><div style=\"display: inline-block; background-color: #fbffeb; padding: 6px; margin: 4px; border: 1px solid #8da1b4; border-radius: 5px; line-height: 60%\"><p style=\"margin-bottom: 0px\"/><p style=\"margin-bottom: 0px\">Profil: <a href=\"StructureDefinition-stockholm-genomic-procedure-laboratory-process.html\">Stockholm Genomic ProcedureLaboratory Process</a></p></div><p><b>Stockholm Genomic Procedure Extension Library Preparation</b>: <a href=\"Procedure-StockholmGenomicProcedureLibraryPreparationExample.html\">Procedure Specimen preparation (procedure)</a></p><p><b>Stockholm Genomic Procedure Extension Nucleic Acid Sequencing</b>: <a href=\"Procedure-StockholmGenomicProcedureNucleicAcidSequencingExample.html\">Procedure: extension = -&gt;DocumentReference: status = current,100000,,-&gt;Specimen: identifier = Placer Identifier: SPEC-1001,Filler Identifier: LAB-2001; status = completed; category = Nucleic acid sequencing (procedure)</a></p><p><b>Stockholm Genomic Procedure Focus Extension</b>: <a href=\"Specimen-StockholmGenomicSpecimenExample.html\">Specimen: identifier = Placer Identifier: SPEC-1001,Filler Identifier: LAB-2001</a></p><p><b>status</b>: Completed</p><p><b>code</b>: <span title=\"Koder:{http://snomed.info/sct 108252007}\">Laboratory procedure (procedure)</span></p><p><b>subject</b>: <a href=\"Patient-StockholmGenomicPatientExample.html\">Anonym patient Female, Födelsedatum: 1985-01-01 ( urn:oid:1.2.3.4.5#P-1001)</a></p><h3>Performers</h3><table class=\"grid\"><tr><td style=\"display: none\">-</td><td><b>Actor</b></td><td><b>OnBehalfOf</b></td></tr><tr><td style=\"display: none\">*</td><td>Identifier: <code>https://example.org/fhir/NamingSystem/organization</code>/example-laboratory</td><td>Identifier: <code>https://example.org/fhir/NamingSystem/organization</code>/example-requester</td></tr></table></div>"
      },
      "extension" : [{
        "url" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/StockholmGenomicProcedureExtensionLibraryPreparation",
        "valueReference" : {
          "reference" : "Procedure/StockholmGenomicProcedureLibraryPreparationExample"
        }
      },
      {
        "url" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-procedure-extension-nucleic-acid-sequencing",
        "valueReference" : {
          "reference" : "Procedure/StockholmGenomicProcedureNucleicAcidSequencingExample"
        }
      },
      {
        "url" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-procedure-extension-focus",
        "valueReference" : {
          "reference" : "Specimen/StockholmGenomicSpecimenExample"
        }
      }],
      "status" : "completed",
      "code" : {
        "coding" : [{
          "system" : "http://snomed.info/sct",
          "code" : "108252007",
          "display" : "Laboratory procedure (procedure)"
        }]
      },
      "subject" : {
        "reference" : "Patient/StockholmGenomicPatientExample"
      },
      "performer" : [{
        "actor" : {
          "type" : "Organization",
          "identifier" : {
            "system" : "https://example.org/fhir/NamingSystem/organization",
            "value" : "example-laboratory"
          }
        },
        "onBehalfOf" : {
          "type" : "Organization",
          "identifier" : {
            "system" : "https://example.org/fhir/NamingSystem/organization",
            "value" : "example-requester"
          }
        }
      }]
    },
    "request" : {
      "method" : "POST",
      "url" : "Procedure"
    }
  },
  {
    "fullUrl" : "https://example.org/fhir/Procedure/StockholmGenomicProcedureLibraryPreparationExample",
    "resource" : {
      "resourceType" : "Procedure",
      "id" : "StockholmGenomicProcedureLibraryPreparationExample",
      "meta" : {
        "profile" : ["https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-procedure-library-preparation"]
      },
      "text" : {
        "status" : "extensions",
        "div" : "<div xmlns=\"http://www.w3.org/1999/xhtml\"><a name=\"Procedure_StockholmGenomicProcedureLibraryPreparationExample\"> </a><p class=\"res-header-id\"><b>Genererad berättande text: Procedure StockholmGenomicProcedureLibraryPreparationExample</b></p><a name=\"StockholmGenomicProcedureLibraryPreparationExample\"> </a><a name=\"hcStockholmGenomicProcedureLibraryPreparationExample\"> </a><div style=\"display: inline-block; background-color: #fbffeb; padding: 6px; margin: 4px; border: 1px solid #8da1b4; border-radius: 5px; line-height: 60%\"><p style=\"margin-bottom: 0px\"/><p style=\"margin-bottom: 0px\">Profil: <a href=\"StructureDefinition-stockholm-genomic-procedure-library-preparation.html\">Stockholm Genomic Library Preparation</a></p></div><p><b>Stockholm Genomic Library Preparation Extension Panel Name</b>: Test panel</p><p><b>Stockholm Genomic Procedure Focus Extension</b>: <a href=\"Specimen-StockholmGenomicSpecimenExample.html\">Specimen: identifier = Placer Identifier: SPEC-1001,Filler Identifier: LAB-2001</a></p><p><b>partOf</b>: <a href=\"Procedure-StockholmGenomicProcedureLaboratoryProcessExample.html\">Procedure Laboratory procedure (procedure)</a></p><p><b>status</b>: Completed</p><p><b>code</b>: <span title=\"Koder:{http://snomed.info/sct 56245008}\">Specimen preparation (procedure)</span></p><p><b>subject</b>: <a href=\"Patient-StockholmGenomicPatientExample.html\">Anonym patient Female, Födelsedatum: 1985-01-01 ( urn:oid:1.2.3.4.5#P-1001)</a></p><h3>Performers</h3><table class=\"grid\"><tr><td style=\"display: none\">-</td><td><b>Actor</b></td><td><b>OnBehalfOf</b></td></tr><tr><td style=\"display: none\">*</td><td>Identifier: <code>https://example.org/fhir/NamingSystem/organization</code>/example-laboratory</td><td>Identifier: <code>https://example.org/fhir/NamingSystem/organization</code>/example-requester</td></tr></table><p><b>usedReference</b>: <a href=\"Device-BioinformaticsPipelineDevice-Example.html\">Device: extension = urn:placeholder:device-documentation:bioinformatics-pipeline; identifier = UUID:1b6b25f0-1a1f-4b66-9c3e-9df2a9c6d0a1; status = active; manufacturer = Laboratory - Bioinformatics; serialNumber = BIOINF-PIPELINE-0001; type = Bioinformatic pipeline</a></p></div>"
      },
      "extension" : [{
        "url" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-library-preparation-extension-panel-name",
        "valueString" : "Test panel"
      },
      {
        "url" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-procedure-extension-focus",
        "valueReference" : {
          "reference" : "Specimen/StockholmGenomicSpecimenExample"
        }
      }],
      "partOf" : [{
        "reference" : "Procedure/StockholmGenomicProcedureLaboratoryProcessExample"
      }],
      "status" : "completed",
      "code" : {
        "coding" : [{
          "system" : "http://snomed.info/sct",
          "code" : "56245008",
          "display" : "Specimen preparation (procedure)"
        }]
      },
      "subject" : {
        "reference" : "Patient/StockholmGenomicPatientExample"
      },
      "performer" : [{
        "actor" : {
          "type" : "Organization",
          "identifier" : {
            "system" : "https://example.org/fhir/NamingSystem/organization",
            "value" : "example-laboratory"
          }
        },
        "onBehalfOf" : {
          "type" : "Organization",
          "identifier" : {
            "system" : "https://example.org/fhir/NamingSystem/organization",
            "value" : "example-requester"
          }
        }
      }],
      "usedReference" : [{
        "reference" : "Device/BioinformaticsPipelineDevice-Example"
      }]
    },
    "request" : {
      "method" : "POST",
      "url" : "Procedure"
    }
  },
  {
    "fullUrl" : "https://example.org/fhir/Procedure/StockholmGenomicProcedureNucleicAcidSequencingExample",
    "resource" : {
      "resourceType" : "Procedure",
      "id" : "StockholmGenomicProcedureNucleicAcidSequencingExample",
      "meta" : {
        "profile" : ["https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-procedure-nucleic-acid-sequencing"]
      },
      "text" : {
        "status" : "extensions",
        "div" : "<div xmlns=\"http://www.w3.org/1999/xhtml\"><a name=\"Procedure_StockholmGenomicProcedureNucleicAcidSequencingExample\"> </a><p class=\"res-header-id\"><b>Genererad berättande text: Procedure StockholmGenomicProcedureNucleicAcidSequencingExample</b></p><a name=\"StockholmGenomicProcedureNucleicAcidSequencingExample\"> </a><a name=\"hcStockholmGenomicProcedureNucleicAcidSequencingExample\"> </a><div style=\"display: inline-block; background-color: #fbffeb; padding: 6px; margin: 4px; border: 1px solid #8da1b4; border-radius: 5px; line-height: 60%\"><p style=\"margin-bottom: 0px\"/><p style=\"margin-bottom: 0px\">Profil: <a href=\"StructureDefinition-stockholm-genomic-procedure-nucleic-acid-sequencing.html\">Stockholm Nucleic Acid Sequencing</a></p></div><p><b>Stockholm Genomic Procedure Nucleic Acid Sequencing Result</b>: <a href=\"DocumentReference-StockholmGenomicDataFileExample.html\">DocumentReference: status = current</a></p><p><b>Stockholm Genomic Nucleic Acid Sequencing Extension Number of Reads</b>: 100000</p><blockquote><p><b>Stockholm Genomic Nucleic Acid Sequencing Extension Read Cycle</b></p><ul><li>cycle-count: 151</li><li>read-type: <span title=\"Koder:{https://pub.regionstockholm.se/fhir/gdr/CodeSystem/stockholm-genomic-read-type-cs PE}\">Paired-end read</span></li></ul></blockquote><p><b>Stockholm Genomic Procedure Focus Extension</b>: <a href=\"Specimen-StockholmGenomicSpecimenExample.html\">Specimen: identifier = Placer Identifier: SPEC-1001,Filler Identifier: LAB-2001</a></p><p><b>partOf</b>: <a href=\"Procedure-StockholmGenomicProcedureLaboratoryProcessExample.html\">Procedure Laboratory procedure (procedure)</a></p><p><b>status</b>: Completed</p><p><b>category</b>: <span title=\"Koder:{http://snomed.info/sct 117040002}\">Nucleic acid sequencing (procedure)</span></p><p><b>subject</b>: <a href=\"Patient-StockholmGenomicPatientExample.html\">Anonym patient Female, Födelsedatum: 1985-01-01 ( urn:oid:1.2.3.4.5#P-1001)</a></p><h3>Performers</h3><table class=\"grid\"><tr><td style=\"display: none\">-</td><td><b>Actor</b></td><td><b>OnBehalfOf</b></td></tr><tr><td style=\"display: none\">*</td><td>Identifier: <code>https://example.org/fhir/NamingSystem/organization</code>/example-laboratory</td><td>Identifier: <code>https://example.org/fhir/NamingSystem/organization</code>/example-requester</td></tr></table><p><b>usedReference</b>: <a href=\"Device-BioinformaticsPipelineDevice-Example.html\">Device: extension = urn:placeholder:device-documentation:bioinformatics-pipeline; identifier = UUID:1b6b25f0-1a1f-4b66-9c3e-9df2a9c6d0a1; status = active; manufacturer = Laboratory - Bioinformatics; serialNumber = BIOINF-PIPELINE-0001; type = Bioinformatic pipeline</a></p></div>"
      },
      "extension" : [{
        "url" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-nucleic-acid-sequencing-extension-result",
        "valueReference" : {
          "reference" : "DocumentReference/StockholmGenomicDataFileExample"
        }
      },
      {
        "url" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-nas-number-of-reads",
        "valueInteger" : 100000
      },
      {
        "extension" : [{
          "url" : "cycle-count",
          "valueInteger" : 151
        },
        {
          "url" : "read-type",
          "valueCodeableConcept" : {
            "coding" : [{
              "system" : "https://pub.regionstockholm.se/fhir/gdr/CodeSystem/stockholm-genomic-read-type-cs",
              "code" : "PE",
              "display" : "Paired-end read"
            }],
            "text" : "Paired-end read"
          }
        }],
        "url" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-nas-read-cycle"
      },
      {
        "url" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-procedure-extension-focus",
        "valueReference" : {
          "reference" : "Specimen/StockholmGenomicSpecimenExample"
        }
      }],
      "partOf" : [{
        "reference" : "Procedure/StockholmGenomicProcedureLaboratoryProcessExample"
      }],
      "status" : "completed",
      "category" : {
        "coding" : [{
          "system" : "http://snomed.info/sct",
          "code" : "117040002",
          "display" : "Nucleic acid sequencing (procedure)"
        }]
      },
      "subject" : {
        "reference" : "Patient/StockholmGenomicPatientExample"
      },
      "performer" : [{
        "actor" : {
          "type" : "Organization",
          "identifier" : {
            "system" : "https://example.org/fhir/NamingSystem/organization",
            "value" : "example-laboratory"
          }
        },
        "onBehalfOf" : {
          "type" : "Organization",
          "identifier" : {
            "system" : "https://example.org/fhir/NamingSystem/organization",
            "value" : "example-requester"
          }
        }
      }],
      "usedReference" : [{
        "reference" : "Device/BioinformaticsPipelineDevice-Example"
      }]
    },
    "request" : {
      "method" : "POST",
      "url" : "Procedure"
    }
  },
  {
    "fullUrl" : "https://example.org/fhir/Procedure/StockholmGenomicStudyAnalysisProcedureExample",
    "resource" : {
      "resourceType" : "Procedure",
      "id" : "StockholmGenomicStudyAnalysisProcedureExample",
      "meta" : {
        "profile" : ["https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-study-analysis-procedure"]
      },
      "text" : {
        "status" : "extensions",
        "div" : "<div xmlns=\"http://www.w3.org/1999/xhtml\"><a name=\"Procedure_StockholmGenomicStudyAnalysisProcedureExample\"> </a><p class=\"res-header-id\"><b>Genererad berättande text: Procedure StockholmGenomicStudyAnalysisProcedureExample</b></p><a name=\"StockholmGenomicStudyAnalysisProcedureExample\"> </a><a name=\"hcStockholmGenomicStudyAnalysisProcedureExample\"> </a><div style=\"display: inline-block; background-color: #fbffeb; padding: 6px; margin: 4px; border: 1px solid #8da1b4; border-radius: 5px; line-height: 60%\"><p style=\"margin-bottom: 0px\"/><p style=\"margin-bottom: 0px\">Profil: <a href=\"StructureDefinition-stockholm-genomic-study-analysis-procedure.html\">Stockholm Genomic Study Analysis Procedure</a></p></div><p><b>Stockholm Genomic Study Analysis Extension Analysis Pipeline</b>: <a href=\"Device-BioinformaticsPipelineDevice-Example.html\">Device: extension = urn:placeholder:device-documentation:bioinformatics-pipeline; identifier = UUID:1b6b25f0-1a1f-4b66-9c3e-9df2a9c6d0a1; status = active; manufacturer = Laboratory - Bioinformatics; serialNumber = BIOINF-PIPELINE-0001; type = Bioinformatic pipeline</a></p><p><b>status</b>: Completed</p><p><b>category</b>: <span title=\"Koder:{http://terminology.hl7.org/CodeSystem/observation-category laboratory}\">Laboratory</span></p><p><b>subject</b>: <a href=\"Patient-StockholmGenomicPatientExample.html\">Anonym patient Female, Födelsedatum: 1985-01-01 ( urn:oid:1.2.3.4.5#P-1001)</a></p></div>"
      },
      "extension" : [{
        "url" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-study-analysis-extension-analysis-pipeline",
        "valueReference" : {
          "reference" : "Device/BioinformaticsPipelineDevice-Example"
        }
      }],
      "status" : "completed",
      "category" : {
        "coding" : [{
          "system" : "http://terminology.hl7.org/CodeSystem/observation-category",
          "code" : "laboratory"
        }]
      },
      "subject" : {
        "reference" : "Patient/StockholmGenomicPatientExample"
      }
    },
    "request" : {
      "method" : "POST",
      "url" : "Procedure"
    }
  },
  {
    "fullUrl" : "https://example.org/fhir/DocumentReference/StockholmGenomicDataFileExample",
    "resource" : {
      "resourceType" : "DocumentReference",
      "id" : "StockholmGenomicDataFileExample",
      "meta" : {
        "profile" : ["https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-data-file"]
      },
      "text" : {
        "status" : "generated",
        "div" : "<div xmlns=\"http://www.w3.org/1999/xhtml\"><a name=\"DocumentReference_StockholmGenomicDataFileExample\"> </a><p class=\"res-header-id\"><b>Genererad berättande text: DocumentReference StockholmGenomicDataFileExample</b></p><a name=\"StockholmGenomicDataFileExample\"> </a><a name=\"hcStockholmGenomicDataFileExample\"> </a><div style=\"display: inline-block; background-color: #fbffeb; padding: 6px; margin: 4px; border: 1px solid #8da1b4; border-radius: 5px; line-height: 60%\"><p style=\"margin-bottom: 0px\"/><p style=\"margin-bottom: 0px\">Profil: <a href=\"StructureDefinition-stockholm-genomic-data-file.html\">Stockholm Genomic Data File</a></p></div><p><b>status</b>: Current</p><blockquote><p><b>content</b></p><h3>Attachments</h3><table class=\"grid\"><tr><td style=\"display: none\">-</td><td><b>ContentType</b></td><td><b>Url</b></td><td><b>Title</b></td><td><b>Creation</b></td></tr><tr><td style=\"display: none\">*</td><td>application/gzip</td><td><a href=\"https://example.org/files/sample.fastq.gz\">https://example.org/files/sample.fastq.gz</a></td><td>sample.fastq.gz</td><td>2026-01-02</td></tr></table></blockquote></div>"
      },
      "status" : "current",
      "content" : [{
        "attachment" : {
          "contentType" : "application/gzip",
          "url" : "https://example.org/files/sample.fastq.gz",
          "title" : "sample.fastq.gz",
          "creation" : "2026-01-02"
        }
      }]
    },
    "request" : {
      "method" : "POST",
      "url" : "DocumentReference"
    }
  }]
}

```
