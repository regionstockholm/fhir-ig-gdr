# Stockholm Genomic Procedure Focus Extension - Region Stockholm Genomic Data Repository FHIR Implementation Guide v0.1.0

## Extension: Stockholm Genomic Procedure Focus Extension 

**Context of Use**

**Usage info**

**Användningar:**

* Använd denna Extension: [Stockholm Genomic ProcedureLaboratory Process](StructureDefinition-stockholm-genomic-procedure-laboratory-process.md), [Stockholm Genomic Library Preparation](StructureDefinition-stockholm-genomic-procedure-library-preparation.md) and [Stockholm Nucleic Acid Sequencing](StructureDefinition-stockholm-genomic-procedure-nucleic-acid-sequencing.md)
* Exempel för denna Extension: [Bundle/StockholmGenomicBundleExample](Bundle-StockholmGenomicBundleExample.md), [Procedure/StockholmGenomicProcedureLaboratoryProcessExample](Procedure-StockholmGenomicProcedureLaboratoryProcessExample.md), [Procedure/StockholmGenomicProcedureLibraryPreparationExample](Procedure-StockholmGenomicProcedureLibraryPreparationExample.md) and [Procedure/StockholmGenomicProcedureNucleicAcidSequencingExample](Procedure-StockholmGenomicProcedureNucleicAcidSequencingExample.md)

Du kan också kontrollera [användningar i FHIR IG-statistiken](https://packages2.fhir.org/xig/resource/regionstockholm.gdr|current/StructureDefinition/StructureDefinition-stockholm-genomic-procedure-extension-focus.json)

### Formella vyer av extensioninnehåll

 [Beskrivningsdifferentialer, ögonblicksbilder och andra representationer](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#structure-definitions). 

*  [Differentialtabell](#tabs-diff) 
*  [Ögonblicksbildstabell](#tabs-snap) 
*  [Statistik/referenser](#tabs-summ) 
*  [Alla](#tabs-all) 

Denna struktur är härledd från [Extension](http://hl7.org/fhir/R4/extensibility.html#Extension) 

#### Begränsningar

Denna struktur är härledd från [Extension](http://hl7.org/fhir/R4/extensibility.html#Extension) 

 **Differentialvy** 

Denna struktur är härledd från [Extension](http://hl7.org/fhir/R4/extensibility.html#Extension) 

 **Ögonblicksbildsvy** 

#### Begränsningar

Denna struktur är härledd från [Extension](http://hl7.org/fhir/R4/extensibility.html#Extension) 

 

Andra representationer av profilen: [CSV](../StructureDefinition-stockholm-genomic-procedure-extension-focus.csv), [Excel](../StructureDefinition-stockholm-genomic-procedure-extension-focus.xlsx), [Schematron](../StructureDefinition-stockholm-genomic-procedure-extension-focus.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "stockholm-genomic-procedure-extension-focus",
  "url" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-procedure-extension-focus",
  "version" : "0.1.0",
  "name" : "StockholmGenomicProcedureExtensionFocus",
  "title" : "Stockholm Genomic Procedure Focus Extension",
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
  "description" : "Extension that identifies the specimen that is the focus of a genomic procedure.",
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
      "short" : "Stockholm Genomic Procedure Focus Extension",
      "definition" : "Extension that identifies the specimen that is the focus of a genomic procedure."
    },
    {
      "id" : "Extension.extension",
      "path" : "Extension.extension",
      "max" : "0"
    },
    {
      "id" : "Extension.url",
      "path" : "Extension.url",
      "fixedUri" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-procedure-extension-focus"
    },
    {
      "id" : "Extension.value[x]",
      "path" : "Extension.value[x]",
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-specimen"]
      }]
    }]
  }
}

```
