# Required Things for the Project

## 1) Tools You Will Use (Finalized)
- Advanced Excel
- SQL
- Power BI

Not using Python, R, machine learning, or Tableau.

## 2) Project Idea (Practical Implementation)
Build a dropout-focused analytics system for an online learning platform where:
- SQL prepares clean, analysis-ready data,
- Excel is used for validation, quick pivot analysis, and business-ready summary sheets,
- Power BI delivers an interactive management dashboard for retention decisions.

Main business questions:
1. Who is at risk of dropout?
2. When in the journey do they drop?
3. Which behaviors signal dropout early?
4. Which interventions (notifications/support) improve re-engagement?

## 3) Dataset Inventory (All 7 Tables)

### Dimension Tables
1. **dim_students** (student profile master)
   - Grain: one row per student
   - Key: `student_id`
   - Use: demographics, country, device preference, subscription, account attributes

2. **dim_courses** (course catalogue master)
   - Grain: one row per course
   - Key: `course_id`
   - Use: category, difficulty, instructor metadata, price and quality attributes

### Fact Tables
3. **fact_enrollments** (primary fact table)
   - Grain: one row per student-course enrollment
   - Key: `enrollment_id`
   - Foreign keys: `student_id`, `course_id`
   - Core KPI flag: `dropped_out` (1/0)

4. **fact_sessions**
   - Grain: one row per login session
   - Key: `session_id`
   - Foreign keys: `enrollment_id`, `student_id`, `course_id`
   - Use: session behavior, time-of-day engagement, bounce trends

5. **fact_quiz_attempts**
   - Grain: one row per quiz attempt
   - Key: `quiz_attempt_id`
   - Foreign keys: `enrollment_id`, `student_id`, `course_id`
   - Use: score behavior, first-quiz effect, retake patterns

6. **fact_notifications**
   - Grain: one row per notification sent
   - Key: `notification_id`
   - Foreign keys: `student_id`, `course_id`
   - Use: delivered/opened/clicked/conversion funnel analysis

7. **fact_support_tickets**
   - Grain: one row per support ticket
   - Key: `ticket_id`
   - Foreign keys: `enrollment_id`, `student_id`, `course_id`
   - Use: support friction and dropout-related issue analysis

## 4) Data Model Idea (Star Schema for SQL + Power BI)

### Recommended Relationship Structure
- `dim_students.student_id` (1) → (*) all fact tables on `student_id`
- `dim_courses.course_id` (1) → (*) all fact tables on `course_id`
- `fact_enrollments.enrollment_id` (1) → (*)
  - `fact_sessions.enrollment_id`
  - `fact_quiz_attempts.enrollment_id`
  - `fact_support_tickets.enrollment_id`

### Relationship Rules
- Cardinality: one-to-many from dimensions to facts
- Cross-filter direction in Power BI: single direction from dimension to fact (use bidirectional only when absolutely required)
- Keep `fact_enrollments` as the central analytical fact for dropout KPIs
- Validate orphaned `enrollment_id` rows before final model publish

### Optional (Recommended) Date Dimension
Create a `dim_date` table and connect date keys for:
- enrollment date
- session date
- quiz attempt date
- notification sent date
- ticket created/resolved date

This improves time-intelligence reporting in Power BI and structured trend tables in Excel.

## 5) Data Cleaning Requirements (Mandatory)
- Standardize mixed date formats:
  - `dim_students.registration_date`
  - `fact_enrollments.enrollment_date`
- Convert float-style ages to integer (`age` values like 22.0)
- Handle nulls explicitly before every aggregation
- Handle empty strings:
  - `fact_enrollments.dropout_week` (blank when not dropped)
  - `fact_enrollments.completion_date` (blank when dropped)
- Validate and handle orphaned keys:
  - `fact_sessions.enrollment_id`
  - `fact_support_tickets.enrollment_id`

## 6) SQL Requirements (Core Analysis Layer)
- Build cleaned views/CTEs for each table
- Build KPI-ready SQL outputs for:
  1. overall dropout rate
  2. dropout by subscription plan
  3. dropout by difficulty
  4. dropout by country
  5. dropout by age group
  6. average progress at dropout
  7. average inactivity days before dropout
  8. notification conversion rate
  9. top support ticket category among dropouts
  10. revenue lost to dropouts
- Keep SQL compatible (MySQL/PostgreSQL/SQL Server style)

## 7) Advanced Excel Requirements
- Build structured tables for cleaned exports
- Create PivotTables for each KPI slice
- Use Power Query for format standardization and null handling checks
- Use formulas for audit checks (missing keys, duplicate keys, invalid dates)
- Create a one-page executive summary sheet with KPI cards and variance notes

## 8) Power BI Requirements

### Minimum Report Pages
1. Executive Overview
2. Dropout Segmentation
3. Engagement Risk Signals
4. Notifications & Re-engagement
5. Support Friction & Resolution

### Mandatory Slicers
- Date range
- Subscription plan
- Course category
- Difficulty level
- Country

### Required DAX/Measures (minimum set)
- Total Enrollments
- Total Dropouts
- Dropout Rate %
- Completion Rate %
- Avg Progress %
- Avg Inactivity Days
- Notification Open Rate %
- Notification Click-to-Open %
- Notification Conversion %
- Revenue Lost from Dropouts

## 9) Business Output Requirements
- Top 5 actionable recommendations tied to exact table + column
- Plain-English insight under each major KPI
- Segment-level intervention suggestions (plan, difficulty, region)
- Expected impact summary: retention, revenue, learner experience

## 10) Final Delivery Checklist
- [ ] Data cleaning logic documented (SQL + Excel)
- [ ] Data model relationships validated
- [ ] KPI SQL queries finalized and tested
- [ ] Excel validation workbook completed
- [ ] Power BI dashboard completed and interactive
- [ ] Final recommendations and manager summary ready
