# PRSB Data Model Pipeline

Welcome to the **PRSB Data Model Pipeline** wiki.
This project provides a complete workflow for transforming [[Professional Record Standards Body (PRSB)](https://theprsb.org/)](https://theprsb.org/) healthcare information standards into structured models and interoperable formats.

The pipeline is designed to:

* Convert PRSB JSON specifications into a common XML format.
* Import the XML into **Sparx Enterprise Architect (EA)**.
* Enrich and transform models for semantic quality and consistency.
* Export models to multiple healthcare interoperability formats.

---

## What you’ll find here

This wiki is your guide to:

1. **Understanding the pipeline** — what it does and why it’s useful.
2. **Using the tools** — from the .NET JSON-to-XML converter to EA import/export scripts.
3. **Working with examples** — input JSONs and expected outputs.
4. **Extending the pipeline** — adding new exporters, handling new PRSB standards.

---

## Pipeline Overview

**Stages:**

1. **JSON to XML Conversion**
   Converts PRSB JSON into an XML structure optimised for EA import.
2. **EA Import**
   Brings the XML into EA as a structured class model.
3. **EA Transformation**
   Enhances the model with metadata, terminology links, and normalised structure.
4. **Exporters**
   Generates implementation artefacts in formats such as:

   * FHIR Questionnaire
   * CDISC ODM
   * REDCap
   * HL7 CDA
   * Lime Survey
   * openEHR
   * DDI Lifecycle & DDI-CDI

---

Quick Links

[Getting Started](https://github.com/AgileHealthInformatics/prsb-datamodel-pipeline/blob/main/README.md) — How to install, build, and run the tools.

[JSON to XML Conversion](https://github.com/AgileHealthInformatics/prsb-datamodel-pipeline/tree/main/tools/json-xml-converter-dotnet) — Detailed process and usage.

EA Import — How to import PRSB XML into Enterprise Architect.

EA Transformation — Enrichment and normalisation steps.

Exporters — Generating output for various healthcare standards.

Examples — Sample input/output files.

## Who is this for?

* **Health informaticians** implementing PRSB standards.
* **Data architects** ensuring semantic interoperability.
* **Developers** building healthcare applications that consume PRSB-based models.
* **Researchers** aligning datasets with PRSB definitions.

---

## Feedback and Contributions

This is an **open-source, read-only public repository**.
You can:

* View and clone the repository.
* Suggest improvements via [issues](https://github.com/AgileHealthInformatics/prsb-datamodel-pipeline/issues) or pull requests (if enabled).
* Use the wiki to understand and adopt the pipeline in your own workflows.