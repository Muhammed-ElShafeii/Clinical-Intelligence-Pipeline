Clinical Intelligence Pipeline
Transforming Raw Healthcare Data into Executive-Ready Insights — End-to-End Data Engineering & BI

================================================================================
TABLE OF CONTENTS
================================================================================

  1. Project Overview
  2. Tech Stack
  3. Repository Structure
  4. Data Architecture
  5. Key Insights
  6. Power BI Dashboards
  7. How to Run

================================================================================
1. PROJECT OVERVIEW
================================================================================

BUSINESS PROBLEM
----------------
A multi-department healthcare clinic was operating with fragmented, uncleaned
appointment and patient data spread across four raw Excel sheets. Critical
business questions — Which departments generate the most revenue? Why are
patients cancelling? What is the insurance distribution across the patient
population? — could not be answered reliably due to missing values, inconsistent
records, and the absence of a structured data model.

SOLUTION
--------
We built a complete, production-ready data pipeline that ingests raw operational
data, applies systematic data cleaning and validation, and outputs a dimensional
star schema (Data Warehouse) ready for direct connection to Power BI. The result
is a suite of three interactive executive dashboards covering revenue performance,
patient demographics, and provider productivity — enabling data-driven decisions
across clinic operations.

================================================================================
2. TECH STACK
================================================================================

  Layer                | Technology                  | Purpose
  ---------------------|-----------------------------|---------------------------------
  Data Ingestion       | Python, Pandas, openpyxl    | Multi-sheet Excel extraction
  Data Cleaning        | Python, Pandas              | Null handling, imputation, standardisation
  Data Modelling       | Python, Pandas              | Star schema design & surrogate key generation
  Data Warehouse       | Excel (DWH.xlsx)            | Structured dimensional output
  Data Transformation  | Power Query (Power BI)      | Additional dimension enrichment
  Visualisation        | Microsoft Power BI          | Interactive executive dashboards
  DAX                  | Power BI DAX                | Dim_Date table & calculated measures
  Environment          | Jupyter Notebook            | Reproducible, documented pipeline

================================================================================
3. REPOSITORY STRUCTURE
================================================================================

  clinical-intelligence-pipeline/
  |
  |-- data/
  |   |-- Raw_Data_File.xlsx              (Source: 4 raw operational sheets)
  |   |-- Source_Cleaned_Data.xlsx        (Output of Cleaning.ipynb)
  |   `-- Star_Schema_Cleaned_Data.xlsx   (Output of Schema.ipynb / DWH)
  |
  |-- notebooks/
  |   |-- Cleaning.ipynb                  (Stage 1: Data cleaning & imputation)
  |   `-- Schema.ipynb                    (Stage 2: Star schema construction)
  |
  |-- dashboards/
  |   `-- Clinical_Intelligence.pbix      (Power BI report file)
  |
  `-- readme.txt

================================================================================
4. DATA ARCHITECTURE
================================================================================

PIPELINE OVERVIEW
-----------------

  Raw Excel (4 Sheets)
          |
          v
  [ Stage 1: Cleaning.ipynb ]
    - Null imputation
    - Cross-table enrichment
    - Payment logic inference
    - String standardisation
          |
          v
  [ Cleaned Flat File ]
          |
          v
  [ Stage 2: Schema.ipynb ]
    - Dimension table extraction
    - Surrogate key generation
    - Fact table construction
          |
          v
  [ Star Schema DWH (Excel) ]
          |
          v
  [ Power BI — Power Query & DAX ]
    - Dim_Payment_Method enriched with "Cancelled" row (Power Query)
    - Dim_Date built natively using DAX
          |
          v
  [ 3 Executive Dashboards ]


STAGE 1 — DATA CLEANING (Cleaning.ipynb)
-----------------------------------------
The raw dataset contained 4 sheets (Appointments, Patients, Providers, Payments)
with the following issues addressed:

  Missing Value Strategy:

  Column               | Strategy                                         | Rationale
  ---------------------|--------------------------------------------------|---------------------------------------------
  Neighbourhood        | Cross-table lookup via PatientID -> "Unknown"    | Preserve geographic data across records
  InsuranceType        | Inferred as "Self-Pay" for direct payment types  | Business logic: direct payers are self-pay
  CancellationReason   | Filled with "Not_Cancelled"                      | Null = appointment completed
  PaymentAmount        | Filled with 0.0                                  | Nulls validated as cancelled/no-show only
  PaymentMethod        | "Cancelled" for cancellations; "Unpaid" for rest | Preserves payment semantics for BI filtering

  Cross-Table Enrichment:
  A key design decision was using sorted groupby + .last() to extract the most
  recent known value per patient before imputing nulls — ensuring data integrity
  across both the Appointments and Patients tables simultaneously.


STAGE 2 — STAR SCHEMA DESIGN (Schema.ipynb)
--------------------------------------------
The cleaned flat data was restructured into a Kimball-style star schema:

                      [ Dim_Date (built in Power BI via DAX) ]
                                        |
  [ Dim_Patient (440) ] <-- [ Fact_Appointments (500) ] --> [ Dim_Provider (20) ]
                                        |
                          [ Dim_Payment_Method (6) ]

  Table                | Grain                  | Key Columns
  ---------------------|------------------------|-------------------------------------------
  Fact_Appointments    | One row per appt.      | AppointmentID, PatientID, ProviderID, PM_ID,
                       |                        | PaymentAmount, AppointmentStatus, CancellationReason
  Dim_Patient          | One row per patient    | Demographics, insurance type, health conditions
  Dim_Provider         | One row per provider   | Role, department, hire date, active status
  Dim_Payment_Method   | One row per method     | Surrogate PM_ID, PaymentMethod label
                       | (6 rows)               | Cash, Check, Credit Card, Debit Card,
                       |                        | Insurance, Cancelled
                       |                        | Row added via Power Query in Power BI
  Dim_Date             | One row per date       | Built natively in Power BI using DAX


  NOTE ON DIM_DATE (DAX)
  ----------------------
  The Dim_Date table was not generated from the Python pipeline. It was created
  directly inside Power BI using a DAX calculated table, covering the full date
  range of the dataset (Jan 2023 – Dec 2025). This is the standard best practice
  for date intelligence in Power BI, enabling built-in time-intelligence functions
  such as TOTALYTD, SAMEPERIODLASTYEAR, and DATEADD.

  NOTE ON DIM_PAYMENT_METHOD (Power Query)
  -----------------------------------------
  The original Python script generated 5 payment method rows. A 6th row —
  "Cancelled" — was added directly in Power BI via Power Query to ensure that
  cancelled appointments are correctly represented in the payment dimension and
  can be filtered cleanly in all visuals.

================================================================================
5. KEY INSIGHTS
================================================================================

REVENUE & OPERATIONS
--------------------
  - Total Revenue: $107.09K across Jan 2023 – Dec 2025, with Pediatrics leading
    at $47K (44%), followed by Orthopedics at $27K.
  - Revenue YTD: $1.79K, with 2024 showing a strong mid-year spike (Jun–Jul)
    driven by Pediatrics volume.
  - Average Lead Time: 15.45 days — a significant operational bottleneck for
    patient scheduling.

CANCELLATION ANALYSIS
---------------------
  - Cancellation Rate: 11.60% — 81 of 500 appointments were cancelled.
  - Patient Requests are the leading cancellation driver (34 cases), followed by
    Doctor Unavailability (19) and Emergency (18) — indicating both supply-side
    and demand-side risks.
  - Pediatrics records the highest raw cancellation count (13 cases), proportional
    to its volume dominance.

PATIENT & INSURANCE INTELLIGENCE
---------------------------------
  - Self-Pay (97 patients) and Private Insurance (93) are the two largest coverage
    groups — together representing ~43% of the patient base.
  - Medicaid (90) and VA (82) form a substantial government-insured segment that
    warrants dedicated operational workflows.
  - Diabetes prevalence peaks sharply in the 60+ Senior cohort (97 confirmed
    cases), while Teen patients (13–18) represent a minimal clinical footprint.
  - The Norte neighbourhood leads patient origination with 97 patients, highlighting
    a clear geographic concentration of the patient base.

PROVIDER PRODUCTIVITY
---------------------
  - Dr. Mia Rodriguez leads appointment volume (30 appointments) while also
    ranking in the top 3 for revenue ($7.3K) — the highest efficiency provider.
  - Doctors generate the highest revenue at $42K across 183 appointments, but
    Specialists achieve a higher revenue-per-visit ratio at $22K / 110 appointments.
  - 20 providers across 5 roles, with 13 currently active.

================================================================================
6. POWER BI DASHBOARDS
================================================================================

The Power BI report contains three pages, each targeting a distinct audience.

  1. EXECUTIVE OVERVIEW
     Audience: Clinic Directors & Finance
     KPI cards for Total Revenue, Revenue YTD, Cancellation Rate %, and Avg Lead
     Time. Revenue distribution by department, monthly trend lines (2023 vs. 2024),
     and top 5 provider revenue leaderboard.

  2. PATIENT INTELLIGENCE
     Audience: Clinical & Operations Teams
     Revenue by age group and gender, diabetes prevalence by age cohort, patient
     geographic distribution (top neighbourhoods), and insurance coverage treemap.

  3. PROVIDER PRODUCTIVITY & RELIABILITY
     Audience: HR & Department Heads
     Revenue vs. Appointment Volume combo chart by provider role, cancellation
     reason matrix by department, and cancellation root cause treemap.

================================================================================
7. HOW TO RUN
================================================================================

PREREQUISITES
-------------
  - Python 3.9+
  - Jupyter Notebook or JupyterLab
  - Microsoft Power BI Desktop

STEP 1 — Clone the Repository
------------------------------
  git clone https://github.com/YOUR_USERNAME/clinical-intelligence-pipeline.git
  cd clinical-intelligence-pipeline

STEP 2 — Install Dependencies
------------------------------
  pip install pandas openpyxl jupyterlab

STEP 3 — Run the Pipeline (in order)
--------------------------------------
  # Clean the raw data
  jupyter notebook notebooks/Cleaning.ipynb

  # Build the star schema
  jupyter notebook notebooks/Schema.ipynb

  NOTE: Ensure Raw_Data_File.xlsx is present in the same directory as
  Cleaning.ipynb before running Step 1.

STEP 4 — Open the Power BI Dashboard
--------------------------------------
  1. Open dashboards/Clinical_Intelligence.pbix in Power BI Desktop.
  2. If prompted, update the data source path to your local
     Star_Schema_Cleaned_Data.xlsx file.
  3. Click Refresh to reload all visuals.
  4. Dim_Date and the "Cancelled" row in Dim_Payment_Method are already
     embedded in the .pbix file — no manual steps required.


