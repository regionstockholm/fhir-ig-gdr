# Stockholm Genomic Data File example - Region Stockholm Genomic Data Repository FHIR Implementation Guide v0.1.0

## Exempel DocumentReference: Stockholm Genomic Data File example

Profil: [Stockholm Genomic Data File](StructureDefinition-stockholm-genomic-data-file.md)

**status**: Current

> **content**

### Attachments

| | | | | |
| :--- | :--- | :--- | :--- | :--- |
| - | **ContentType** | **Url** | **Title** | **Creation** |
| * | application/gzip | [https://example.org/files/sample.fastq.gz](https://example.org/files/sample.fastq.gz) | sample.fastq.gz | 2026-01-02 |




## Resource Content

```json
{
  "resourceType" : "DocumentReference",
  "id" : "StockholmGenomicDataFileExample",
  "meta" : {
    "profile" : ["https://pub.regionstockholm.se/fhir/implementationguide/gdr/StructureDefinition/stockholm-genomic-data-file"]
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
}

```
