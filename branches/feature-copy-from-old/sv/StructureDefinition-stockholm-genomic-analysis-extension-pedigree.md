# Genomic Study Analysis Extension Pedigree - Region Stockholm Genomic Data Repository FHIR Implementation Guide v0.1.0

## Extension: Genomic Study Analysis Extension Pedigree 

**Context of Use**

**Usage info**

**Användningar:**

* Använd denna Extension: [Stockholm Genomic Study Analysis Procedure](StructureDefinition-stockholm-genomic-study-analysis-procedure.md)

Du kan också kontrollera [användningar i FHIR IG-statistiken](https://packages2.fhir.org/xig/resource/regionstockholm.gdr|current/StructureDefinition/StructureDefinition-stockholm-genomic-analysis-extension-pedigree.json)

### Formella vyer av extensioninnehåll

 [Beskrivningsdifferentialer, ögonblicksbilder och andra representationer](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

*  [Differentialtabell](#tabs-diff) 
*  [Ögonblicksbildstabell](#tabs-snap) 
*  [Statistik/referenser](#tabs-summ) 
*  [Alla](#tabs-all) 

Denna struktur är härledd från [Extension](http://hl7.org/fhir/R4/extensibility.html#Extension) 

#### Terminologibindningar (differential)

#### Terminologibindningar

#### Begränsningar

Denna struktur är härledd från [Extension](http://hl7.org/fhir/R4/extensibility.html#Extension) 

 **Differentialvy** 

Denna struktur är härledd från [Extension](http://hl7.org/fhir/R4/extensibility.html#Extension) 

#### Terminologibindningar (differential)

 **Ögonblicksbildsvy** 

#### Terminologibindningar

#### Begränsningar

Denna struktur är härledd från [Extension](http://hl7.org/fhir/R4/extensibility.html#Extension) 

 

Andra representationer av profilen: [CSV](../StructureDefinition-stockholm-genomic-analysis-extension-pedigree.csv), [Excel](../StructureDefinition-stockholm-genomic-analysis-extension-pedigree.xlsx), [Schematron](../StructureDefinition-stockholm-genomic-analysis-extension-pedigree.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "stockholm-genomic-analysis-extension-pedigree",
  "url" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-analysis-extension-pedigree",
  "version" : "0.1.0",
  "name" : "StockholmGenomicAnalysisExtensionPedigree",
  "title" : "Genomic Study Analysis Extension Pedigree",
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
  "description" : "Genomic Study Analysis Extension Pedigree",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "SE",
      "display" : "Sweden"
    }]
  }],
  "fhirVersion" : "4.0.1",
  "mapping" : [{
    "identity" : "rim",
    "uri" : "http://hl7.org/v3",
    "name" : "RIM Mapping"
  }],
  "kind" : "complex-type",
  "abstract" : false,
  "context" : [{
    "type" : "element",
    "expression" : "Procedure"
  }],
  "type" : "Extension",
  "baseDefinition" : "http://hl7.org/fhir/StructureDefinition/Extension",
  "derivation" : "constraint",
  "differential" : {
    "element" : [{
      "id" : "Extension",
      "path" : "Extension",
      "short" : "Genomic Study Analysis Extension Pedigree",
      "definition" : "Genomic Study Analysis Extension Pedigree"
    },
    {
      "id" : "Extension.extension:file",
      "path" : "Extension.extension",
      "sliceName" : "file",
      "short" : "GenomicStudy.analysis.input.file",
      "min" : 0,
      "max" : "1",
      "mustSupport" : true
    },
    {
      "id" : "Extension.extension:file.extension",
      "path" : "Extension.extension.extension",
      "max" : "0"
    },
    {
      "id" : "Extension.extension:file.url",
      "path" : "Extension.extension.url",
      "fixedUri" : "file"
    },
    {
      "id" : "Extension.extension:file.value[x]",
      "path" : "Extension.extension.value[x]",
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-data-file"]
      }]
    },
    {
      "id" : "Extension.extension:type",
      "path" : "Extension.extension",
      "sliceName" : "type",
      "short" : "GenomicStudy.analysis.input.type",
      "min" : 0,
      "max" : "1",
      "mustSupport" : true
    },
    {
      "id" : "Extension.extension:type.extension",
      "path" : "Extension.extension.extension",
      "max" : "0"
    },
    {
      "id" : "Extension.extension:type.url",
      "path" : "Extension.extension.url",
      "fixedUri" : "type"
    },
    {
      "id" : "Extension.extension:type.value[x]",
      "path" : "Extension.extension.value[x]",
      "min" : 1,
      "type" : [{
        "code" : "CodeableConcept"
      }],
      "binding" : {
        "strength" : "preferred",
        "valueSet" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/ValueSet/stockholm-genomic-study-data-format-vs"
      }
    },
    {
      "id" : "Extension.extension:type.value[x].coding",
      "path" : "Extension.extension.value[x].coding",
      "min" : 1,
      "max" : "1"
    },
    {
      "id" : "Extension.extension:type.value[x].coding.code",
      "path" : "Extension.extension.value[x].coding.code",
      "min" : 1,
      "fixedCode" : "PED"
    },
    {
      "id" : "Extension.extension:type.value[x].coding.display",
      "path" : "Extension.extension.value[x].coding.display",
      "min" : 1,
      "fixedString" : "pedigree"
    },
    {
      "id" : "Extension.extension:generatedBy",
      "path" : "Extension.extension",
      "sliceName" : "generatedBy",
      "min" : 0,
      "max" : "0"
    },
    {
      "id" : "Extension.extension:generatedBy.url",
      "path" : "Extension.extension.url",
      "fixedUri" : "generatedBy"
    },
    {
      "id" : "Extension.url",
      "path" : "Extension.url",
      "fixedUri" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-analysis-extension-pedigree"
    },
    {
      "id" : "Extension.value[x]",
      "path" : "Extension.value[x]",
      "max" : "0"
    }]
  }
}

```
