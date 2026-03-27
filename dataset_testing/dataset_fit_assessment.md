# Dataset Fit Assessment

## File Tested
- student's dropout dataset.csv

## Quick Profiling Results
- Total rows: **4,424**
- Total columns: **35**
- Target classes:
  - Dropout: **1,421**
  - Enrolled: **794**
  - Graduate: **2,209**
- Dropout rate (all rows): **32.12%**
- Dropout rate (Dropout vs Graduate only): **39.15%**
- Blank/null check from CSV import: **no blank fields detected**

## Comparison Against Your Project Design

### 1) Data Architecture Fit
Your project is designed for a **7-table LMS star schema**:
- dim_students
- dim_courses
- fact_enrollments (primary)
- fact_sessions
- fact_quiz_attempts
- fact_notifications
- fact_support_tickets

This new dataset is a **single flat table** and does not include the required relationship keys:
- `student_id` (missing)
- `course_id` (missing)
- `enrollment_id` (missing)

**Result:** ❌ Not compatible with your current data model and relationship plan.

### 2) KPI Fit (from required_things.md)
Required KPIs include:
- dropout by subscription plan
- dropout by course difficulty
- notification conversion rate
- top support ticket category among dropouts
- revenue lost to dropouts

This dataset does not contain fields for:
- subscription plan
- course difficulty metadata
- notification events
- support tickets
- pricing/revenue

**Result:** ❌ Cannot produce most of your required KPI pack.

### 3) Benchmark Fit (from project_context.txt)
Your project benchmark expects overall dropout around **71.9%** for your generated LMS data.
This dataset shows dropout around **32.12%** (or **39.15%** if excluding Enrolled).

**Result:** ❌ Strong mismatch with your calibrated project assumptions.

### 4) Domain Fit
This dataset appears to be the common academic student-success style dataset (with coded fields like `Application mode`, `Nacionality`, semester curricular-unit metrics, and `Target`).
It is useful for **education attrition studies**, but not for your **platform behavior + intervention analytics** design.

**Result:** ⚠️ Partially related to dropout topic, but not aligned to your LMS product analytics scope.

## Final Recommendation
Use this file only as a **secondary reference dataset** (optional comparison section), not as your main project dataset.

For your actual project deliverables (SQL + Advanced Excel + Power BI), continue with your original 7-table LMS dataset because it matches:
- your problem statement,
- your KPI requirements,
- your dashboard blueprint,
- your star-schema relationships.

## If You Still Want to Use This Dataset
You would need to **change project scope** to a single-table academic attrition study and rewrite:
- project idea,
- required KPIs,
- dashboard pages,
- business recommendations.
