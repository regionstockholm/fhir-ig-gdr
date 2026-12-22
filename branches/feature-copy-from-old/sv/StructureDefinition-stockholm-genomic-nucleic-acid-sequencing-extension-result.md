# Stockholm Genomic Procedure Nucleic Acid Sequencing Result - Region Stockholm Genomic Data Repository FHIR Implementation Guide v0.1.0

## Extension: Stockholm Genomic Procedure Nucleic Acid Sequencing Result 

**Context of Use**

**Usage info**

**Användningar:**

* Använd denna Extension: [Stockholm Nucleic Acid Sequencing](StructureDefinition-stockholm-genomic-procedure-nucleic-acid-sequencing.md)
* Exempel för denna Extension: [Bundle/StockholmGenomicBundleExample](Bundle-StockholmGenomicBundleExample.md) and [Procedure/StockholmGenomicProcedureNucleicAcidSequencingExample](Procedure-StockholmGenomicProcedureNucleicAcidSequencingExample.md)

Du kan också kontrollera [användningar i FHIR IG-statistiken](https://packages2.fhir.org/xig/resource/regionstockholm.gdr|current/StructureDefinition/StructureDefinition-stockholm-genomic-nucleic-acid-sequencing-extension-result.json)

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

 

Andra representationer av profilen: [CSV](../StructureDefinition-stockholm-genomic-nucleic-acid-sequencing-extension-result.csv), [Excel](../StructureDefinition-stockholm-genomic-nucleic-acid-sequencing-extension-result.xlsx), [Schematron](../StructureDefinition-stockholm-genomic-nucleic-acid-sequencing-extension-result.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "stockholm-genomic-nucleic-acid-sequencing-extension-result",
  "url" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-nucleic-acid-sequencing-extension-result",
  "version" : "0.1.0",
  "name" : "StockholmGenomicNucleicAcidSequencingExtensionResult",
  "title" : "Stockholm Genomic Procedure Nucleic Acid Sequencing Result",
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
  "description" : "Extension",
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
      "short" : "Stockholm Genomic Procedure Nucleic Acid Sequencing Result",
      "definition" : "Extension"
    },
    {
      "id" : "Extension.extension",
      "path" : "Extension.extension",
      "max" : "0"
    },
    {
      "id" : "Extension.url",
      "path" : "Extension.url",
      "fixedUri" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-nucleic-acid-sequencing-extension-result"
    },
    {
      "id" : "Extension.value[x]",
      "path" : "Extension.value[x]",
      "type" : [{
        "code" : "Reference",
        "targetProfile" : ["https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-data-file"]
      }]
    }]
  }
}

```
