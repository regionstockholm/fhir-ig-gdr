# Stockholm Genomic Nucleic Acid Sequencing Extension Read Cycle - Region Stockholm Genomic Data Repository FHIR Implementation Guide v0.1.0

## Extension: Stockholm Genomic Nucleic Acid Sequencing Extension Read Cycle 

**Context of Use**

**Usage info**

**Användningar:**

* Använd denna Extension: [Stockholm Nucleic Acid Sequencing](StructureDefinition-stockholm-genomic-procedure-nucleic-acid-sequencing.md)
* Exempel för denna Extension: [Bundle/StockholmGenomicBundleExample](Bundle-StockholmGenomicBundleExample.md) and [Procedure/StockholmGenomicProcedureNucleicAcidSequencingExample](Procedure-StockholmGenomicProcedureNucleicAcidSequencingExample.md)

Du kan också kontrollera [användningar i FHIR IG-statistiken](https://packages2.fhir.org/xig/resource/regionstockholm.gdr|current/StructureDefinition/StructureDefinition-stockholm-genomic-nas-read-cycle.json)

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

 

Andra representationer av profilen: [CSV](../StructureDefinition-stockholm-genomic-nas-read-cycle.csv), [Excel](../StructureDefinition-stockholm-genomic-nas-read-cycle.xlsx), [Schematron](../StructureDefinition-stockholm-genomic-nas-read-cycle.sch) 



## Resource Content

```json
{
  "resourceType" : "StructureDefinition",
  "id" : "stockholm-genomic-nas-read-cycle",
  "url" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-nas-read-cycle",
  "version" : "0.1.0",
  "name" : "StockholmGenomicNucleicAcidSequencingExtensionReadCycle",
  "title" : "Stockholm Genomic Nucleic Acid Sequencing Extension Read Cycle",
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
  "description" : "Complex extension for read cycle and read type in nucleic acid sequencing.",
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
      "short" : "Stockholm Genomic Nucleic Acid Sequencing Extension Read Cycle",
      "definition" : "Complex extension for read cycle and read type in nucleic acid sequencing."
    },
    {
      "id" : "Extension.extension",
      "path" : "Extension.extension",
      "min" : 2
    },
    {
      "id" : "Extension.extension:cycle-count",
      "path" : "Extension.extension",
      "sliceName" : "cycle-count",
      "short" : "Read cycle count",
      "definition" : "Numeric read cycle count used in sequencing.",
      "min" : 1,
      "max" : "1",
      "mustSupport" : true
    },
    {
      "id" : "Extension.extension:cycle-count.extension",
      "path" : "Extension.extension.extension",
      "max" : "0"
    },
    {
      "id" : "Extension.extension:cycle-count.url",
      "path" : "Extension.extension.url",
      "fixedUri" : "cycle-count"
    },
    {
      "id" : "Extension.extension:cycle-count.value[x]",
      "path" : "Extension.extension.value[x]",
      "min" : 1,
      "type" : [{
        "code" : "integer"
      }]
    },
    {
      "id" : "Extension.extension:read-type",
      "path" : "Extension.extension",
      "sliceName" : "read-type",
      "short" : "Read type",
      "definition" : "Specifies whether the read is paired-end or single-end.",
      "min" : 1,
      "max" : "1",
      "mustSupport" : true
    },
    {
      "id" : "Extension.extension:read-type.extension",
      "path" : "Extension.extension.extension",
      "max" : "0"
    },
    {
      "id" : "Extension.extension:read-type.url",
      "path" : "Extension.extension.url",
      "fixedUri" : "read-type"
    },
    {
      "id" : "Extension.extension:read-type.value[x]",
      "path" : "Extension.extension.value[x]",
      "min" : 1,
      "type" : [{
        "code" : "CodeableConcept"
      }],
      "binding" : {
        "strength" : "required",
        "valueSet" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/ValueSet/stockholm-genomic-read-type-vs"
      }
    },
    {
      "id" : "Extension.url",
      "path" : "Extension.url",
      "fixedUri" : "https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-nas-read-cycle"
    },
    {
      "id" : "Extension.value[x]",
      "path" : "Extension.value[x]",
      "max" : "0"
    }]
  }
}

```
