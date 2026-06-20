# NeuroCardia

<p align="center">
  <strong>AI-powered cardiology information system for digital ECG workflows, DICOM acquisition, 1D ResNet ECG classification, and clinician-reviewed report generation.</strong>
</p>

<p align="center">
  <img src="assets/screenshots/home-page.jpeg" alt="NeuroCardia home page" width="900">
</p>

<p align="center">
  <a href="reports/neurocardia-project-report.pdf">Project Report</a> ·
  <a href="#system-architecture">Architecture</a> ·
  <a href="#ai-layer">AI Layer</a> ·
  <a href="#product-screens">Product Screens</a>
</p>

## Overview

NeuroCardia is a final-year project built to modernize one of the most common but still painfully manual workflows in cardiology: ECG acquisition, interpretation, reporting, and long-term retrieval.

In many hospitals, ECG records are still handled as paper slips, thermal printouts, scattered files, and handwritten notes. NeuroCardia turns that into a connected web-based cardiology information system where receptionists register patients, technicians acquire ECG scans from DICOM-compatible machines, AI models produce structured diagnostic assistance, and doctors review, edit, approve, and export final reports.

The production/client implementation is not open-sourced because the source code belongs to a private external/company context. This repository is a public showcase and technical case study built from the project report.

## What NeuroCardia Solves

- **Manual ECG queues** where patients, visits, scans, and reports are tracked separately.
- **Lost or fading paper ECGs** that make follow-up comparison difficult.
- **Inconsistent report formats** across residents and consultants.
- **Slow retrieval of historical ECG records** during repeat visits.
- **Disconnected ECG machines and patient information systems**.
- **Lack of AI-assisted triage and structured interpretation** in high-volume cardiology centers.

## Product Flow

```mermaid
flowchart LR
    A["Patient Registration"] --> B["Visit Creation"]
    B --> C["DICOM Worklist"]
    C --> D["ECG Acquisition"]
    D --> E["DICOM Store Listener"]
    E --> F["AI ECG Classification"]
    F --> G["Draft Report"]
    G --> H["Doctor Review"]
    H --> I["Approved PDF Report"]
    I --> J["Long-Term Patient History"]
```

Doctors remain fully in control. The AI suggests, summarizes, and drafts, but the final diagnostic report is only official after clinician review and approval.

## Product Screens

### Admin Dashboard

<img src="assets/screenshots/admin-dashboard.png" alt="NeuroCardia admin dashboard" width="900">

### Patient and Visit Workflow

<p>
  <img src="assets/screenshots/add-patient.jpeg" alt="Add patient screen" width="430">
  <img src="assets/screenshots/add-visit.jpeg" alt="Add visit screen" width="430">
</p>

### ECG Reports and Doctor Workspace

<p>
  <img src="assets/screenshots/ecg-reports.jpeg" alt="ECG reports screen" width="430">
  <img src="assets/screenshots/doctor-dashboard.jpeg" alt="Doctor dashboard" width="430">
</p>

### Review, Detail, and Analytics

<p>
  <img src="assets/screenshots/doctor-reports.jpeg" alt="Doctor reports screen" width="430">
  <img src="assets/screenshots/report-details.jpeg" alt="Report details screen" width="430">
</p>

<img src="assets/screenshots/doctor-analytics.jpeg" alt="Doctor analytics dashboard" width="900">

## AI Layer

The ECG classification module was designed around a **1D ResNet-style architecture** for raw ECG signal learning, following the direction established by PTB-XL benchmark work where ResNet and Inception-based convolutional models performed strongly across ECG analysis tasks.

NeuroCardia’s model layer was built to support:

- 12-lead ECG waveform classification.
- PTB-XL-style diagnostic grouping and benchmarking.
- AI-assisted rhythm and abnormality detection.
- Confidence-aware diagnostic suggestions.
- Structured report drafting for clinician review.
- Future explainability through lead-level attention or saliency visualization.

During project experimentation, the 1D ResNet approach produced benchmark-level accuracy competitive with the PTB-XL authors’ ResNet-style baseline direction. The key product decision was not to replace doctors, but to place the model inside a human-in-the-loop reporting workflow.

## System Architecture

NeuroCardia follows a modular web architecture with separate responsibilities for the browser UI, Django application layer, DICOM listener, AI inference service, PostgreSQL database, and file storage.

<img src="assets/architecture/system-architecture.jpeg" alt="NeuroCardia system architecture" width="900">

The report describes a three-tier structure:

- **Presentation layer:** browser-based interface for doctors, admins, receptionists, and technicians.
- **Application layer:** Django backend for authentication, role-based access, patient/visit workflows, report orchestration, and API coordination.
- **Data layer:** PostgreSQL for structured records, with DICOM ECG files and generated PDFs stored in organized file storage.

The AI inference service is kept separate from the main web application so that models can be updated, validated, or replaced without rewriting the core information system.

## Database and Domain Design

<img src="assets/architecture/er-diagram.jpeg" alt="NeuroCardia entity relationship diagram" width="900">

<img src="assets/architecture/class-diagram.jpeg" alt="NeuroCardia class diagram" width="900">

The domain model is centered around users, role-specific profiles, patients, visits, ECG studies, reports, and doctor approval. This structure keeps clinical workflow traceable from registration to final report export.

## Core Features

| Area | Capability |
| --- | --- |
| Patient Management | Register patients, search records, retrieve history |
| Visit Tracking | Link every ECG scan to a specific patient visit |
| DICOM Integration | Receive ECG data from DICOM-compliant ECG machines over hospital network |
| AI Classification | Analyze ECG waveforms with a 1D ResNet-style model |
| Report Generation | Generate structured draft reports from ECG findings |
| Doctor Review | Allow clinicians to edit, approve, and finalize reports |
| PDF Export | Export approved reports with patient details, waveform, model output, and signature |
| Role-Based Access | Separate admin, doctor, receptionist, and technician workflows |
| Auditability | Keep user actions and report state transitions traceable |

## Tech Stack

- **Backend:** Django
- **Database:** PostgreSQL
- **Frontend:** HTML, CSS, Bootstrap, JavaScript
- **Medical Interoperability:** DICOM Modality Worklist and DICOM Store workflow
- **AI / ML:** Python, TensorFlow or PyTorch, 1D ResNet-style ECG classifier
- **Storage:** relational metadata plus organized ECG/PDF file storage
- **Deployment Target:** on-premise hospital network with no internet dependency required

## Testing Snapshot

The report documents 9 evaluated test cases, all passing during the project test phase:

- User registration
- User login
- Patient registration
- Add patient visit
- ECG device integration
- ECG acquisition
- AI classification
- AI report generation
- Patient record search

Reported test metrics:

| Metric | Result |
| --- | ---: |
| Test cases | 9 |
| Passed | 9 |
| Failed | 0 |
| Defect density | 0% |
| Test effectiveness | 100% |

## Repository Scope

This repository intentionally contains:

- Public project README
- Final-year-project report
- Screenshots extracted from the report
- Architecture and design diagrams
- Product and technical case-study documentation

It intentionally does **not** contain:

- Proprietary/company-owned source code
- Model weights or checkpoints
- Patient data
- DICOM ECG files
- Environment variables
- API keys or credentials
- Deployment configuration

## Report

Read the full report here:

[reports/neurocardia-project-report.pdf](reports/neurocardia-project-report.pdf)

## Status

NeuroCardia is preserved here as a public final-year-project showcase. The project demonstrates a realistic path toward an AI-assisted cardiology information system: DICOM-first acquisition, structured patient workflows, strong ECG classification research, clinician-reviewed reporting, and hospital-ready on-premise deployment thinking.

## Reference Context

The AI direction was influenced by PTB-XL benchmark literature, especially work showing that ResNet and Inception-style convolutional architectures are strong ECG baselines:

- Strodthoff et al., **Deep Learning for ECG Analysis: Benchmarks and Insights from PTB-XL**.
