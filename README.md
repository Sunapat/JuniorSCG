# Web-Based Application for Monitoring Leg Swelling

A web-based clinical system for monitoring leg swelling and measuring leg volume directly from 2D images has been developed as a collaborative undergraduate project between **MUICT** and **SCG**, with planned clinical field testing in Ubon Ratchathani Province.

## Overview and Challenges

Currently, the hospital lacks accessible, standardized tools for direct leg volume measurement. Most physicians rely on visual observation or manual circumference measurements, which cannot reliably detect subtle volume changes. While CT scans can measure volume, they are only performed when medically indicated, outside of routine monitoring.

This project aims to provide an accessible web-based tool which can be used by both desktop and mobile devices, It generates a 3D leg model from 2D images to calculate real-world volume and circumference, targeting a measurement error rate of **3%** (reduced from 40%). Initial testing shows an average error rate of **3%–5%** (pending validation with larger sample sizes).

## Target Users and Roles

- **Administrator:** Manages the central patient database. (Registration, searching, viewing, editing, deleting) and assigning or reassigning supervising physicians.

- **Physicians:** Accessible only to assigned patients. Manage general patient details, upload leg photos (left, right, or both), run 3D imaging, adjust cutting planes, record diagnoses and blood test results, review up to the last 10 physician visits, and generate PDF reports.

- **Patients:** Indirect beneficiaries who are not logged in. Physicians download and send generated PDF summary reports to patients.

## System Modules

### 1. Authentication and Membership System
- Login with username/password 1. Role-based access control using **JWT tokens** (Administrator/Doctor)

- Role-specific navigation and user profile viewing

### 2. Patient Management System
- **Central Patient Database** (Administrator): Full CRUD management and doctor assignment - Clinical Dashboard (Doctor): View assigned patient information and visit history (last 10 visits)

- **Leg Measurement and 3D Simulation:** Upload standard and non-standard leg photos (if required), verify via AI Framing Gate, create a 3D leg model, check circumference/volume. And confirm results from temporary storage to permanent history.

- **PDF Report Generator:** Select patient and visit record to export clinical summary report in PDF format.

## 3D Processing Process (GPU Level)

The main 3D volumetric image computation process runs on the GPU through 7 sub-processes:

| Step | Name | Description |

| :--- | :--- | :--- |

| **Step 0** | Framing Gate | Image validation using ArUco (`DICT_5X5_250`), DINO and SAM ground point determination |

| **Step 1** | VGGT Inference | 3D point mapping from 2D image using `VGGT-1B` (~50 seconds) |
| **Step 2** | Point Cloud Export | Export prediction to point cloud `.ply` with noise filtering |
| **Step 3** | Segmentation and Detection | Segment legs and reference boxes using `DBSCAN` and detect marker bars. |
| **Step 4** | Surface Creation | Create a 3D mesh from cloud points using Poisson/Alpha Shape |
| **Step 5** | Waterproofing Repair | Repair the mesh surface to a waterproof geometric shape using `PyMeshFix` |

| **Step 6** | Volume Calculation | Calculate the actual volume (`cm³` / `L`) calibrated against ArUco reference boxes |

## Technologies Used

- **3D Processing and AI Pipeline:** Python (exporting 3D models to `.ply` and `.stl` files)
- **3D Web Rendering:** TypeScript, Three.js
- **Authentication:** JWT (JSON Web Token)
- **Reporting:** Exporting to PDF files

## Current State and Branching

- **Web Application:** Currently in the interactive simulation, backend architecture, and database integration phase. (Supports image uploading and 3D model storage) Under development

- **Latest stable processing version:** `Champ P3` (including bug fixes from previous versions and improved automatic detection)

## Project Roadmap

- **December 14:** Preliminary testing preparation meeting

- **December 17:** Routine data collection from participants

- **January:** Phase 1 fieldwork in Ubon Ratchathani to gather needs from 10 physicians, aiming to perform testing on 20-30 general patients by the end of January.

- **March – April:** Phase 2 fieldwork for personnel training and collection of real patient data (awaiting approval from the Army Medical Department Ethics Committee)

- **Phase 3:** Clinical deployment monitoring and ongoing technical support
