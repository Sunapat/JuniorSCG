# Leg Swelling Monitoring Web Application

A web-based clinical system for tracking leg swelling and directly measuring leg volume from 2D photographs. Developed as a collaborative senior project between **MUICT** and **SCG**, with clinical field testing planned in Ubon Ratchathani Province.

## Overview & Problem Statement

Hospitals currently lack standardized, accessible tools for direct leg volume measurement. Physicians primarily rely on visual observation or manual circumference measurement, which cannot reliably detect minor volume changes. While CT scans can measure volume, they are only performed when clinically indicated for other reasons rather than for routine monitoring.

This project aims to provide an accessible browser-based tool (supporting both desktop and mobile devices) that reconstructs 3D leg models from 2D photos to calculate real-world volume and circumference, targeting a measurement error rate of **3%** (reduced from 40%; preliminary testing shows an average error rate of **3%–5%** pending larger sample validation).

## Target Users & Roles

- **Admin:** Manages the central patient database (register, search, view, edit, delete) and assigns or reassigns attending physicians.
- **Doctor:** Accesses only assigned patients, manages general patient details, uploads leg photos (left, right, or both legs), runs 3D reconstruction, adjusts cutting planes, records diagnoses and blood test results, reviews up to 10 recent visits, and generates PDF reports.
- **Patients:** Indirect beneficiaries who do not log in to the system; physicians download and provide the generated PDF summary reports to patients.

## System Modules

### 1. Authentication & Member System
- Username/password login with role-based access control using **JWT Tokens** (Admin / Doctor).
- Role-specific navigation and user profile viewing.

### 2. Patient Management System
- **Central Patient Database (Admin):** Full CRUD management and physician assignment.
- **Clinical Dashboard (Doctor):** View assigned patients and visit history (last 10 sessions).
- **Leg Measurement & 3D Simulation:** Upload standardized leg photos and optional plain-leg photos, validate via AI framing gate, generate 3D leg models, inspect circumference/volume, and confirm results from temporary storage to permanent history.
- **PDF Report Generator:** Select patient and visit records to export clinical summary reports in PDF format.

## 3D Processing Pipeline (GPU Tier)

The core image-to-3D volume calculation pipeline executes on GPU via subprocess across 7 stages:

| Stage | Name | Description |
| :--- | :--- | :--- |
| **Stage 0** | Framing Gate | Image validation using ArUco (`DICT_5X5_250`), Grounding DINO, and SAM |
| **Stage 1** | VGGT Inference | 3D point map generation from 2D images via `VGGT-1B` (~50 seconds) |
| **Stage 2** | Point Cloud Export | Export prediction to `.ply` point cloud with noise filtering |
| **Stage 3** | Segment & Detect | Segment leg and reference box via `DBSCAN` and detect marker band |
| **Stage 4** | Surface Reconstruction | Generate 3D mesh from point cloud using Poisson / Alpha Shape |
| **Stage 5** | Watertight Repair | Repair mesh surface to watertight geometry using `PyMeshFix` |
| **Stage 6** | Volume Calculation | Calculate real-world volume (`cm³` / `L`) calibrated against the ArUco reference box |

## Tech Stack

- **3D Processing & AI Pipeline:** Python (outputs `.ply` and `.stl` 3D models)
- **Web 3D Visualization:** TypeScript, Three.js
- **Authentication:** JWT (JSON Web Token)
- **Reporting:** PDF export

## Current Status & Branching

- **Web Application:** Currently in the interactive mock-up stage; back-end architecture and database integration (supporting image uploads and 3D model storage) are under development.
- **Latest Stable Processing Branch:** `Champ P3` (includes bug fixes from earlier versions and automated detection improvements).

## Project Roadmap

- **December 14:** Pre-test preparation meeting.
- **December 17:** Normal subject data collection session.
- **January:** Phase 1 site visit in Ubon Ratchathani to gather requirements from 10 physicians; target completion of 20–30 normal subjects by late January.
- **March – April:** Phase 2 site visit for staff training and real patient data collection (pending IRB approval from the Royal Thai Army Medical Department).
- **Phase 3:** Ongoing clinical usage monitoring and technical support.
