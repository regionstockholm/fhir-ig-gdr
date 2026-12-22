# Resource Region Stockholm Genomic Data Repository FHIR Implementation Guide



## Resource Content

```json
{
  "resourceType" : "ImplementationGuide",
  "id" : "regionstockholm.gdr",
  "language" : "sv",
  "url" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/ImplementationGuide/regionstockholm.gdr",
  "version" : "0.1.0",
  "name" : "RegionStockholmGDR",
  "title" : "Region Stockholm Genomic Data Repository FHIR Implementation Guide",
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
  "description" : "Region Stockholm GDR FHIR Implementation Guide.",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "SE",
      "display" : "Sweden"
    }]
  }],
  "packageId" : "regionstockholm.gdr",
  "license" : "CC0-1.0",
  "fhirVersion" : ["4.0.1"],
  "dependsOn" : [{
    "id" : "hl7tx",
    "extension" : [{
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/implementationguide-dependency-comment",
      "valueMarkdown" : "Automatically added as a dependency - all IGs depend on HL7 Terminology"
    }],
    "uri" : "http://terminology.hl7.org/ImplementationGuide/hl7.terminology",
    "packageId" : "hl7.terminology.r4",
    "version" : "7.5.0"
  },
  {
    "id" : "hl7ext",
    "extension" : [{
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/implementationguide-dependency-comment",
      "valueMarkdown" : "Automatically added as a dependency - all IGs depend on the HL7 Extension Pack"
    }],
    "uri" : "http://hl7.org/fhir/extensions/ImplementationGuide/hl7.fhir.uv.extensions",
    "packageId" : "hl7.fhir.uv.extensions.r4",
    "version" : "5.4.1"
  },
  {
    "id" : "hl7_fhir_us_core",
    "uri" : "http://hl7.org/fhir/us/core/ImplementationGuide/hl7.fhir.us.core",
    "packageId" : "hl7.fhir.us.core",
    "version" : "9.0.0"
  },
  {
    "id" : "hl7_fhir_uv_genomics_reporting",
    "uri" : "http://hl7.org/fhir/uv/genomics-reporting/ImplementationGuide/hl7.fhir.uv.genomics-reporting",
    "packageId" : "hl7.fhir.uv.genomics-reporting",
    "version" : "3.0.0"
  }],
  "definition" : {
    "extension" : [{
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-internal-dependency",
      "valueCode" : "hl7.fhir.uv.tools.r4#1.3.1"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "copyrightyear"
      },
      {
        "url" : "value",
        "valueString" : "2024+"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "releaselabel"
      },
      {
        "url" : "value",
        "valueString" : "ci-build"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "show-inherited-invariants"
      },
      {
        "url" : "value",
        "valueString" : "false"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "usage-stats-opt-out"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "i18n-default-lang"
      },
      {
        "url" : "value",
        "valueString" : "sv"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "autoload-resources"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "path-liquid-template"
      },
      {
        "url" : "value",
        "valueString" : "template/liquid"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "path-liquid-template"
      },
      {
        "url" : "value",
        "valueString" : "input/liquid"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "path-image-source"
      },
      {
        "url" : "value",
        "valueString" : "input/images-source"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "path-image-source"
      },
      {
        "url" : "value",
        "valueString" : "template/images-source"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "path-qa"
      },
      {
        "url" : "value",
        "valueString" : "temp/qa"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "path-temp"
      },
      {
        "url" : "value",
        "valueString" : "temp/pages"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "path-output"
      },
      {
        "url" : "value",
        "valueString" : "output"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "path-suppressed-warnings"
      },
      {
        "url" : "value",
        "valueString" : "input/ignoreWarnings.txt"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "path-history"
      },
      {
        "url" : "value",
        "valueString" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/history.html"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "template-html"
      },
      {
        "url" : "value",
        "valueString" : "template-page.html"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "template-md"
      },
      {
        "url" : "value",
        "valueString" : "template-page-md.html"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "apply-contact"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "apply-context"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "apply-copyright"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "apply-jurisdiction"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "apply-license"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "apply-publisher"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "apply-version"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "apply-wg"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "active-tables"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "fmm-definition"
      },
      {
        "url" : "value",
        "valueString" : "http://hl7.org/fhir/versions.html#maturity"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "propagate-status"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "excludelogbinaryformat"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "tabbed-snapshots"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    }],
    "resource" : [{
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Device"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Device-BioinformaticsPipelineDevice-Example.html"
      }],
      "reference" : {
        "reference" : "Device/BioinformaticsPipelineDevice-Example"
      },
      "name" : "Bioinformatic pipeline device - example",
      "description" : "Example Device instance representing a bioinformatic analysis pipeline used for genomic variant calling.",
      "exampleCanonical" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-device"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CapabilityStatement"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CapabilityStatement-GDRCapabilityStatement.html"
      }],
      "reference" : {
        "reference" : "CapabilityStatement/GDRCapabilityStatement"
      },
      "name" : "GDR Capability Statement",
      "description" : "Server capability statement for the Stockholm Genomic Data Repository (GDR).",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:extension"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-stockholm-genomic-analysis-extension-pedigree.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/stockholm-genomic-analysis-extension-pedigree"
      },
      "name" : "Genomic Study Analysis Extension Pedigree",
      "description" : "Genomic Study Analysis Extension Pedigree",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Device"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Device-NanoporeSequencingPlatform-Example.html"
      }],
      "reference" : {
        "reference" : "Device/NanoporeSequencingPlatform-Example"
      },
      "name" : "Nanopore sequencing platform - example",
      "description" : "Example Device instance representing a nanopore-based gene sequencing platform used for genomic analysis in a clinical setting.",
      "exampleCanonical" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-device"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-stockholm-genomic-device-status-vs.html"
      }],
      "reference" : {
        "reference" : "ValueSet/stockholm-genomic-device-status-vs"
      },
      "name" : "Stockholm Allowed Device Statuses",
      "description" : "Restricts Device.status to active or inactive.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-stockholm-genomic-device.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/stockholm-genomic-device"
      },
      "name" : "Stockholm Device",
      "description" : "Profile for devices and software systems used in genomic workflows, including sequencing platforms and bioinformatics pipelines referenced by procedures and analyses.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-stockholm-genomic-analysis-focus.html"
      }],
      "reference" : {
        "reference" : "ValueSet/stockholm-genomic-analysis-focus"
      },
      "name" : "Stockholm Genomic Analysis Focus",
      "description" : "Biological target or scope of a genomic analysis.\r\nThe members are provisional and require review to confirm the intended\r\nscope of analysis focus.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-stockholm-genomic-analysis-method.html"
      }],
      "reference" : {
        "reference" : "ValueSet/stockholm-genomic-analysis-method"
      },
      "name" : "Stockholm Genomic Analysis Method",
      "description" : "Techniques used to perform genomic analyses.\r\nThe concepts describe the analysis method, rather than the complete\r\nlaboratory procedure or its execution status.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-stockholm-genomic-data-file.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/stockholm-genomic-data-file"
      },
      "name" : "Stockholm Genomic Data File",
      "description" : "Profile for metadata and links to genomic data files included in a case. This resource is referenced from sequencing and analysis workflows to connect produced or consumed files to the clinical context.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "DocumentReference"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "DocumentReference-StockholmGenomicDataFileExample.html"
      }],
      "reference" : {
        "reference" : "DocumentReference/StockholmGenomicDataFileExample"
      },
      "name" : "Stockholm Genomic Data File example",
      "description" : "Example data file for genomic study outputs.",
      "exampleCanonical" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-data-file"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:extension"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-stockholm-genomic-datafile-extension-specimen.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/stockholm-genomic-datafile-extension-specimen"
      },
      "name" : "Stockholm Genomic Data File Extension Specimen",
      "description" : "Extension that links a genomic data file to the specimen it is associated with.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-stockholm-genomic-device-type-cs.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/stockholm-genomic-device-type-cs"
      },
      "name" : "Stockholm Genomic Device Type CodeSystem",
      "description" : "Custom code system representing genomic device types from the mindmap.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-stockholm-genomic-device-type-vs.html"
      }],
      "reference" : {
        "reference" : "ValueSet/stockholm-genomic-device-type-vs"
      },
      "name" : "Stockholm Genomic Device Types",
      "description" : "Allowed types of genomic devices at Stockholm.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-stockholm-genomic-draft-cs.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/stockholm-genomic-draft-cs"
      },
      "name" : "Stockholm Genomic Draft Code System",
      "description" : "Provisional codes used by draft genomic value sets. The codes and their intended meanings require terminology review before use.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:extension"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-stockholm-genomic-extension-device-documentation.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/stockholm-genomic-extension-device-documentation"
      },
      "name" : "Stockholm Genomic Extension Device Documentation",
      "description" : "Extension that links device documentation such as manuals or URLs to a device.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:extension"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-stockholm-genomic-extension-specimen.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/stockholm-genomic-extension-specimen"
      },
      "name" : "Stockholm Genomic Extension Specimen",
      "description" : "Extension that references the specimen associated with a genomic document reference.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Procedure"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Procedure-StockholmGenomicProcedureLaboratoryProcessExample.html"
      }],
      "reference" : {
        "reference" : "Procedure/StockholmGenomicProcedureLaboratoryProcessExample"
      },
      "name" : "Stockholm Genomic Laboratory Process example",
      "description" : "Example laboratory process procedure.",
      "exampleCanonical" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-procedure-laboratory-process"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-stockholm-genomic-procedure-library-preparation.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/stockholm-genomic-procedure-library-preparation"
      },
      "name" : "Stockholm Genomic Library Preparation",
      "description" : "Procedure profile for library preparation performed as part of genomic laboratory workflow. It captures preparation details and links to specimen and devices used in this step.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Procedure"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Procedure-StockholmGenomicProcedureLibraryPreparationExample.html"
      }],
      "reference" : {
        "reference" : "Procedure/StockholmGenomicProcedureLibraryPreparationExample"
      },
      "name" : "Stockholm Genomic Library Preparation example",
      "description" : "Example library preparation procedure.",
      "exampleCanonical" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-procedure-library-preparation"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:extension"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-stockholm-genomic-library-preparation-extension-panel-name.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/stockholm-genomic-library-preparation-extension-panel-name"
      },
      "name" : "Stockholm Genomic Library Preparation Extension Panel Name",
      "description" : "Extension that captures the panel name used during library preparation.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:extension"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-stockholm-genomic-nas-number-of-reads.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/stockholm-genomic-nas-number-of-reads"
      },
      "name" : "Stockholm Genomic Nucleic Acid Sequencing Extension Number of Reads",
      "description" : "Extension that captures the number of reads generated by nucleic acid sequencing.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:extension"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-stockholm-genomic-nas-read-cycle.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/stockholm-genomic-nas-read-cycle"
      },
      "name" : "Stockholm Genomic Nucleic Acid Sequencing Extension Read Cycle",
      "description" : "Complex extension for read cycle and read type in nucleic acid sequencing.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-stockholm-genomic-patient.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/stockholm-genomic-patient"
      },
      "name" : "Stockholm Genomic Patient",
      "description" : "Minimal Patient profile for genomic studies. Exposes only the key elements required: identifier, gender, birthDate and deceased.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Patient"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Patient-StockholmGenomicPatientExample.html"
      }],
      "reference" : {
        "reference" : "Patient/StockholmGenomicPatientExample"
      },
      "name" : "Stockholm Genomic Patient example",
      "description" : "Example patient for genomic study profiles.",
      "exampleCanonical" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-patient"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:extension"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-stockholm-genomic-procedure-extension-laboratory-process.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/stockholm-genomic-procedure-extension-laboratory-process"
      },
      "name" : "Stockholm Genomic Procedure Extension Laboratory Process",
      "description" : "Extension that references the laboratory process associated with a genomic procedure.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:extension"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-StockholmGenomicProcedureExtensionLibraryPreparation.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/StockholmGenomicProcedureExtensionLibraryPreparation"
      },
      "name" : "Stockholm Genomic Procedure Extension Library Preparation",
      "description" : "Extension that references the library preparation activity associated with a genomic procedure.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:extension"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-stockholm-genomic-procedure-extension-nucleic-acid-sequencing.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/stockholm-genomic-procedure-extension-nucleic-acid-sequencing"
      },
      "name" : "Stockholm Genomic Procedure Extension Nucleic Acid Sequencing",
      "description" : "Extension that references the nucleic acid sequencing activity associated with a genomic procedure.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:extension"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-stockholm-genomic-procedure-extension-focus.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/stockholm-genomic-procedure-extension-focus"
      },
      "name" : "Stockholm Genomic Procedure Focus Extension",
      "description" : "Extension that identifies the specimen that is the focus of a genomic procedure.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:extension"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-stockholm-genomic-nucleic-acid-sequencing-extension-result.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/stockholm-genomic-nucleic-acid-sequencing-extension-result"
      },
      "name" : "Stockholm Genomic Procedure Nucleic Acid Sequencing Result",
      "description" : "Extension",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-stockholm-genomic-procedure-status-vs.html"
      }],
      "reference" : {
        "reference" : "ValueSet/stockholm-genomic-procedure-status-vs"
      },
      "name" : "Stockholm Genomic Procedure Status ValueSet",
      "description" : "Begränsar status till endast 'completed' och 'in-progress' för Stockholm Genomic Procedure.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-stockholm-genomic-procedure-laboratory-process.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/stockholm-genomic-procedure-laboratory-process"
      },
      "name" : "Stockholm Genomic ProcedureLaboratory Process",
      "description" : "Represents the laboratory phase of a genomic case and ties together library preparation and nucleic acid sequencing for a specimen. A single genomic study can include multiple laboratory process instances.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-stockholm-genomic-read-type-cs.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/stockholm-genomic-read-type-cs"
      },
      "name" : "Stockholm Genomic Read Type CodeSystem",
      "description" : "Read type used in nucleic acid sequencing quality parameters.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-stockholm-genomic-read-type-vs.html"
      }],
      "reference" : {
        "reference" : "ValueSet/stockholm-genomic-read-type-vs"
      },
      "name" : "Stockholm Genomic Read Type ValueSet",
      "description" : "Allowed read types for sequencing parameters.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-stockholm-genomic-related-person.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/stockholm-genomic-related-person"
      },
      "name" : "Stockholm Genomic Related Person",
      "description" : "The related person profile is used to represent the relationship between the proband and another biological relative. The profile is linked from Patient.link on the proband patient record, and the RelatedPerson resource itself points back to the patient and describes the relationship to the other person.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "RelatedPerson"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "RelatedPerson-StockholmGenomicRelatedPersonExample.html"
      }],
      "reference" : {
        "reference" : "RelatedPerson/StockholmGenomicRelatedPersonExample"
      },
      "name" : "Stockholm Genomic Related Person example",
      "description" : "Example related person for genomic study workflows.",
      "exampleCanonical" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-related-person"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-stockholm-genomic-specimen.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/stockholm-genomic-specimen"
      },
      "name" : "Stockholm Genomic Specimen",
      "description" : "Profile to store the data about the specimen used in the genomic study. It is also used to relate both procedures and result files to a certain specimen.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Specimen"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Specimen-StockholmGenomicSpecimenExample.html"
      }],
      "reference" : {
        "reference" : "Specimen/StockholmGenomicSpecimenExample"
      },
      "name" : "Stockholm Genomic Specimen example",
      "description" : "Example specimen used in a genomic study.",
      "exampleCanonical" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-specimen"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:extension"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-stockholm-genomic-specimen-extension-source.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/stockholm-genomic-specimen-extension-source"
      },
      "name" : "Stockholm Genomic Specimen Extension Source",
      "description" : "Identifies the source or type of specimen used in Stockholm genomic workflows.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:extension"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-stockholm-genomic-specimen-extension-tumour-specimen.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/stockholm-genomic-specimen-extension-tumour-specimen"
      },
      "name" : "Stockholm Genomic Specimen Extension Tumour Specimen",
      "description" : "Indicates whether the specimen is tumour or non-tumour.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-stockholm-genomic-specimen-source.html"
      }],
      "reference" : {
        "reference" : "ValueSet/stockholm-genomic-specimen-source"
      },
      "name" : "Stockholm Genomic Specimen Source",
      "description" : "Original biological material from which the material used for genomic analysis was obtained. For example, DNA may be extracted from a peripheral blood specimen.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-stockholm-genomic-specimen-type.html"
      }],
      "reference" : {
        "reference" : "ValueSet/stockholm-genomic-specimen-type"
      },
      "name" : "Stockholm Genomic Specimen Type",
      "description" : "Types of material used for genomic analysis. In this draft, the scope is extracted nucleic acid material.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-Stockholm-genomic-study-procedure.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/Stockholm-genomic-study-procedure"
      },
      "name" : "Stockholm Genomic Study",
      "description" : "Core GenomicStudy profile that represents a genomic case and connects patient, laboratory process steps, and analysis phase into one coherent clinical context.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Procedure"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Procedure-StockholmGenomicStudyAnalysisProcedureExample.html"
      }],
      "reference" : {
        "reference" : "Procedure/StockholmGenomicStudyAnalysisProcedureExample"
      },
      "name" : "Stockholm Genomic Study Analysis example",
      "description" : "Example study analysis procedure.",
      "exampleCanonical" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-study-analysis-procedure"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:extension"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-stockholm-genomic-study-analysis-extension-analysis-pipeline.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/stockholm-genomic-study-analysis-extension-analysis-pipeline"
      },
      "name" : "Stockholm Genomic Study Analysis Extension Analysis Pipeline",
      "description" : "Extension to reference the analysis pipeline device used in a genomic study analysis.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-stockholm-genomic-study-analysis-procedure.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/stockholm-genomic-study-analysis-procedure"
      },
      "name" : "Stockholm Genomic Study Analysis Procedure",
      "description" : "GenomicStudyAnalysis profile that captures the analysis phase of a genomic case, including input files, output files, tools, and optional pedigree/region context.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-stockholm-genomic-study-data-format-cs.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/stockholm-genomic-study-data-format-cs"
      },
      "name" : "Stockholm Genomic Study Data Format Code System",
      "description" : "Local Stockholm-specific genomic study data format codes.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-stockholm-genomic-study-data-format-vs.html"
      }],
      "reference" : {
        "reference" : "ValueSet/stockholm-genomic-study-data-format-vs"
      },
      "name" : "Stockholm Genomic Study Data Format ValueSet",
      "description" : "Extends the HL7 genomics-reporting genomic-study-data-format value set with Stockholm-specific codes.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Procedure"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Procedure-StockholmGenomicStudyProcedureExample.html"
      }],
      "reference" : {
        "reference" : "Procedure/StockholmGenomicStudyProcedureExample"
      },
      "name" : "Stockholm Genomic Study example",
      "description" : "Example genomic study procedure.",
      "exampleCanonical" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/Stockholm-genomic-study-procedure"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-stockholm-genomic-study-type-cs.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/stockholm-genomic-study-type-cs"
      },
      "name" : "Stockholm Genomic Study Type CodeSystem",
      "description" : "Local Stockholm-specific genomic study type codes.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-Stockholm-genomic-study-type-vs.html"
      }],
      "reference" : {
        "reference" : "ValueSet/Stockholm-genomic-study-type-vs"
      },
      "name" : "Stockholm Genomic Study Type ValueSet",
      "description" : "Value set for genomic study types used in the Stockholm GDR implementation guide. Initial SNOMED CT bindings are included for common sequencing and genomics-analysis concepts and should be validated against the local SNOMED edition before production use.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-stockholm-genomic-bundle.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/stockholm-genomic-bundle"
      },
      "name" : "Stockholm Genomic Submission Bundle",
      "description" : "Transaction bundle used to submit a coherent genomic case to GDR in a single atomic request. Each entry represents one resource in the same genomic case, and internal references are established using temporary fullUrl values (for example urn:uuid:...) before the server assigns final resource IDs. The bundle is processed as a single atomic transaction, so all included resources are created or updated together according to the per-entry request.method and request.url.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Bundle"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Bundle-StockholmGenomicBundleExample.html"
      }],
      "reference" : {
        "reference" : "Bundle/StockholmGenomicBundleExample"
      },
      "name" : "Stockholm Genomic Submission Bundle example",
      "description" : "Example transaction bundle for submitting a genomic case to GDR.",
      "exampleCanonical" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-bundle"
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "StructureDefinition:resource"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "StructureDefinition-stockholm-genomic-procedure-nucleic-acid-sequencing.html"
      }],
      "reference" : {
        "reference" : "StructureDefinition/stockholm-genomic-procedure-nucleic-acid-sequencing"
      },
      "name" : "Stockholm Nucleic Acid Sequencing",
      "description" : "Procedure profile for nucleic acid sequencing performed within the laboratory process of a genomic case, including platform/tool traceability and produced result file links.",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "Procedure"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "Procedure-StockholmGenomicProcedureNucleicAcidSequencingExample.html"
      }],
      "reference" : {
        "reference" : "Procedure/StockholmGenomicProcedureNucleicAcidSequencingExample"
      },
      "name" : "Stockholm Nucleic Acid Sequencing example",
      "description" : "Example nucleic acid sequencing procedure.",
      "exampleCanonical" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-procedure-nucleic-acid-sequencing"
    }],
    "page" : {
      "nameUrl" : "toc.html",
      "title" : "Table of Contents",
      "generation" : "html",
      "page" : [{
        "nameUrl" : "index.html",
        "title" : "Hem",
        "generation" : "markdown"
      },
      {
        "nameUrl" : "introduction.html",
        "title" : "Inledning",
        "generation" : "markdown"
      },
      {
        "nameUrl" : "information-basis.html",
        "title" : "Informationsunderlag",
        "generation" : "markdown"
      },
      {
        "nameUrl" : "use-cases.html",
        "title" : "Användningsfall",
        "generation" : "markdown"
      },
      {
        "nameUrl" : "roles-and-responsibilities.html",
        "title" : "Roller och ansvar",
        "generation" : "markdown"
      },
      {
        "nameUrl" : "mappings.html",
        "title" : "Mappning till profiler",
        "generation" : "markdown"
      },
      {
        "nameUrl" : "rest-interactions.html",
        "title" : "REST-interaktioner och sökparametrar",
        "generation" : "markdown"
      },
      {
        "nameUrl" : "expected-responses.html",
        "title" : "Förväntade svar",
        "generation" : "markdown"
      },
      {
        "nameUrl" : "capabilitystatement.html",
        "title" : "CapabilityStatement",
        "generation" : "markdown"
      },
      {
        "nameUrl" : "error-handling.html",
        "title" : "Felhantering",
        "generation" : "markdown"
      },
      {
        "nameUrl" : "security.html",
        "title" : "Säkerhet och behörighet",
        "generation" : "markdown"
      },
      {
        "nameUrl" : "testing.html",
        "title" : "Testning och validering",
        "generation" : "markdown"
      },
      {
        "nameUrl" : "about.html",
        "title" : "Om",
        "generation" : "markdown"
      },
      {
        "nameUrl" : "downloads.html",
        "title" : "Nedladdningar",
        "generation" : "markdown"
      },
      {
        "nameUrl" : "version-history.html",
        "title" : "Versionshistorik",
        "generation" : "markdown"
      }]
    },
    "parameter" : [{
      "code" : "path-resource",
      "value" : "input/capabilities"
    },
    {
      "code" : "path-resource",
      "value" : "input/examples"
    },
    {
      "code" : "path-resource",
      "value" : "input/extensions"
    },
    {
      "code" : "path-resource",
      "value" : "input/models"
    },
    {
      "code" : "path-resource",
      "value" : "input/operations"
    },
    {
      "code" : "path-resource",
      "value" : "input/profiles"
    },
    {
      "code" : "path-resource",
      "value" : "input/resources"
    },
    {
      "code" : "path-resource",
      "value" : "input/vocabulary"
    },
    {
      "code" : "path-resource",
      "value" : "input/maps"
    },
    {
      "code" : "path-resource",
      "value" : "input/testing"
    },
    {
      "code" : "path-resource",
      "value" : "input/history"
    },
    {
      "code" : "path-resource",
      "value" : "fsh-generated/resources"
    },
    {
      "code" : "path-pages",
      "value" : "input/assets"
    },
    {
      "code" : "path-pages",
      "value" : "input/images"
    },
    {
      "code" : "path-tx-cache",
      "value" : "input-cache/txcache"
    }]
  }
}

```
