# Project Contributors

| Student ID | GitHub user  |
|------------|--------------|
| s245107    | elefantfod   |
| s245782    | charlottehp5 |
| s170287    | s170287      |
| s254228    | Upskak       |

# On how to retrieve data

The data used in this project was collected from the National Cancer Institute - GDC Data Portal via its Cohort Builder. All data belongs to the "Functional Genomic Landscape of Acute Myeloid Leukemia" project, BEATAML1.0-COHORT (data released February 28, 2022; retrieved November 11, 2026). Due to the magnitude of data, only 67 cases and 75 files were selected among 826 cases and 16,794 files total.

The basis of this decision was primarily to ensure the cases shared the same workflow, assay, and primary diagnosis, that is, STAR - Counts, RNAseq, and acute myeloid leukemia with mutated NPM1. Additionally, only open-access files were selected.

A manifest for the selected cases and files is provided in /doc. The pipeline downloads each file automatically via GDC query and TCGAbiolinks package, they can, however, be retrieved manually via the GDC Data Portal/Data Transfer Tool by uploading the manifest IDs.

# Declaration of AI Use

AI was used in process of this project. Copilot, Gemini, and Claude were used as tools for sparring, Socratic tutoring, debugging, and conceptual understanding.

Responses were reviewed carefully, AI was only used to support learning, and not to replace thinking, interpret findings, analysis, and code generation.

All contributors take full accountability and responsibility for all content in the project.
