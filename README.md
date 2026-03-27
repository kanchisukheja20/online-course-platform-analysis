# Online Course Platform Analysis

Business-focused analytics project to identify student dropout risk early in an online learning platform and support targeted retention actions.

## Project Goal

Build a SQL + Excel + Power BI workflow that answers:
- who is at risk,
- when students drop,
- why they drop,
- what interventions can improve retention and revenue.

## Scope

- Allowed tools: SQL, Advanced Excel, Power BI
- Not used: Python, R, machine learning, Tableau

## Repository Structure

- [documentation/idea.md](documentation/idea.md) — project idea, problem, goal, scope, deliverables, success criteria
- [documentation/required_things.md](documentation/required_things.md) — tools, data model rules, cleaning requirements, KPI requirements, dashboard requirements, delivery checklist
- [documentation/project_context.txt](documentation/project_context.txt) — full project context, dataset dictionary (7-table LMS schema), relationship map, benchmarks
- [dataset_testing/dataset_fit_assessment.md](dataset_testing/dataset_fit_assessment.md) — fit assessment of the external single-table dataset against this project design
- [dataset_testing/student's dropout dataset.csv](dataset_testing/student's%20dropout%20dataset.csv) — tested comparison dataset (secondary reference)
- [LICENSE](LICENSE) — license file

## Documentation Index (Start Here)

1. [Project idea](documentation/idea.md)
2. [Detailed requirements](documentation/required_things.md)
3. [Complete project context and data dictionary](documentation/project_context.txt)
4. [Dataset fit assessment](dataset_testing/dataset_fit_assessment.md)

## Data Model Summary

Target analytical design is a 7-table star schema:
- Dimensions: `dim_students`, `dim_courses`
- Facts: `fact_enrollments` (primary), `fact_sessions`, `fact_quiz_attempts`, `fact_notifications`, `fact_support_tickets`

Primary joins:
- `student_id` across all tables
- `course_id` across all tables
- `enrollment_id` from `fact_enrollments` to session/quiz/support fact tables

## Key KPIs

- Overall dropout rate
- Dropout by subscription plan, difficulty, country, age group
- Average progress and inactivity before dropout
- Notification open/click/conversion funnel
- Support friction drivers among dropouts
- Revenue lost to dropout

## Current Dataset Note

The file [dataset_testing/student's dropout dataset.csv](dataset_testing/student's%20dropout%20dataset.csv) is a single flat table and does not match the required 7-table LMS star schema. It is suitable only as a secondary comparison dataset, not as the main project dataset.

## Expected Deliverables

- Cleaned SQL analysis layer
- Excel validation and business summary sheets
- Interactive Power BI dashboard for non-technical managers
- Plain-English recommendations with expected retention and revenue impact
