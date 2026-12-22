# Power BI Document Control Model

A semantic model for tracking engineering documents in a multi-project portfolio: what was issued, what is still to be issued, and what is overdue.

> All data, names and codes here are fictional. The project shows modelling patterns I use as a data analyst in project controls. It contains no company data, code or files.

![Report page with document counts, planned and issued documents by month, status by discipline and overdue documents](dashboard.jpg)

## Open the report

1. Download or clone this repository.
2. Open `document-control.pbip` in Power BI Desktop.
3. Select **Refresh** to load the sample data. It is built into the model, so no database is needed.

## The problem

Engineering projects deliver hundreds of documents, each with several revisions. Reporting on them tends to go wrong in the same ways:

- Each report repeats the same tables and measures, so the numbers stop matching.
- Counting revisions instead of documents inflates the totals.
- Reprogrammed dates overwrite the baseline, which hides the delay.
- One person works on many projects, and each project has many users, so access is hard to control.

This model handles those cases once, and every report page reads from it.

## The model

```mermaid
erDiagram
    dim_project ||--o{ fact_document : "project_id"
    dim_date ||--o{ fact_document : "baseline_date (active)"
    dim_date ||--o{ fact_document : "planned_date (inactive)"
    dim_date ||--o{ fact_document : "first_issue_date (inactive)"
    fact_document {
        string document_code
        string project_id
        string discipline
        date baseline_date
        date planned_date
        date first_issue_date
        string latest_transmittal
        int is_on_time
        int is_exempt
    }
    dim_project {
        string project_id
        string project_name
    }
    dim_date {
        date date
        boolean is_working_day
    }
    security_user_project {
        string user_email
        string project_id
    }
```

`security_user_project` is hidden and has no relationship. It is used only by row-level security.

## Business rules

| Rule | Definition |
|---|---|
| Issued | The document has at least one revision with a transmittal |
| First issue | The lowest revision ID with a transmittal |
| Latest transmittal | The one on the highest revision ID; if it is blank, it stays blank |
| Planned date | The reprogrammed date if there is one, otherwise the baseline |
| Exempt | The most recent exemption request was accepted |
| Overdue | Not issued, planned date before the report date, not exempt |

## SQL: one row per document

The query resolves revisions and exemptions before the data reaches Power BI, so the measures stay simple. It needs window functions (MySQL 8 or later).

```sql
WITH latest_revision AS (
    SELECT document_code, transmittal_no,
           ROW_NUMBER() OVER (PARTITION BY document_code ORDER BY id DESC) AS rn
    FROM document_revisions
),
first_issue AS (
    SELECT document_code, issue_date,
           ROW_NUMBER() OVER (PARTITION BY document_code ORDER BY id) AS rn
    FROM document_revisions
    WHERE transmittal_no IS NOT NULL
),
latest_exemption AS (
    SELECT document_code, status,
           ROW_NUMBER() OVER (PARTITION BY document_code ORDER BY id DESC) AS rn
    FROM exemptions
)
SELECT
    d.document_code,
    d.project_id,
    d.discipline,
    d.baseline_date,
    COALESCE(d.reprogrammed_date, d.baseline_date) AS planned_date,
    f.issue_date AS first_issue_date,
    l.transmittal_no AS latest_transmittal,
    CASE WHEN f.issue_date <= COALESCE(d.reprogrammed_date, d.baseline_date)
         THEN 1 ELSE 0 END AS is_on_time,
    CASE WHEN e.status = 'Accepted' THEN 1 ELSE 0 END AS is_exempt
FROM document_list d
LEFT JOIN latest_revision  l ON l.document_code = d.document_code AND l.rn = 1
LEFT JOIN first_issue      f ON f.document_code = d.document_code AND f.rn = 1
LEFT JOIN latest_exemption e ON e.document_code = d.document_code AND e.rn = 1
ORDER BY d.document_code;
```

## DAX measures

The report date is fixed to match the sample data. In a live report, use `TODAY()`.

```dax
Report Date = DATE ( 2026, 6, 30 )

Documents = COUNTROWS ( fact_document )

Issued =
CALCULATE ( [Documents], NOT ISBLANK ( fact_document[first_issue_date] ) )

To Issue =
CALCULATE ( [Documents], ISBLANK ( fact_document[first_issue_date] ) )

Issued On Time =
CALCULATE ( [Documents], fact_document[is_on_time] = 1 )

On-Time Rate = DIVIDE ( [Issued On Time], [Issued] )

Overdue =
VAR ReportDate = [Report Date]
RETURN
    CALCULATE (
        [Documents],
        ISBLANK ( fact_document[first_issue_date] ),
        NOT ISBLANK ( fact_document[planned_date] ),
        fact_document[planned_date] < ReportDate,
        fact_document[is_exempt] = 0
    )
```

The planned curve can follow the baseline or the reprogrammed dates without duplicating the calendar. `scenario` is a small disconnected table used as a slicer.

```dax
Planned =
SWITCH (
    SELECTEDVALUE ( scenario[scenario], "Baseline" ),
    "Baseline", [Documents],
    "Reprogrammed",
        CALCULATE (
            [Documents],
            USERELATIONSHIP ( fact_document[planned_date], dim_date[date] )
        )
)

Issued by Issue Date =
CALCULATE (
    [Documents],
    NOT ISBLANK ( fact_document[first_issue_date] ),
    USERELATIONSHIP ( fact_document[first_issue_date], dim_date[date] )
)
```

Delays are counted in working days, using a calendar that includes local holidays:

```dax
Avg Working Days Overdue =
VAR ReportDate = [Report Date]
VAR OverdueDocuments =
    FILTER (
        fact_document,
        ISBLANK ( fact_document[first_issue_date] )
            && NOT ISBLANK ( fact_document[planned_date] )
            && fact_document[planned_date] < ReportDate
            && fact_document[is_exempt] = 0
    )
RETURN
    AVERAGEX (
        OverdueDocuments,
        COUNTROWS (
            FILTER (
                ALL ( dim_date ),
                dim_date[date] > fact_document[planned_date]
                    && dim_date[date] <= ReportDate
                    && dim_date[is_working_day]
            )
        ) + 0
    )
```

## Row-level security

One role covers every user. Access is a row in a table, not a new role per project.

Filter on `dim_project`:

```dax
dim_project[project_id]
    IN CALCULATETABLE (
        VALUES ( security_user_project[project_id] ),
        security_user_project[user_email] = USERPRINCIPALNAME ()
    )
```

Filter on `security_user_project`, so that users cannot read each other's access:

```dax
security_user_project[user_email] = USERPRINCIPALNAME ()
```

## Sample data

`document_list`

| document_code | project_id | discipline | baseline_date | reprogrammed_date |
|---|---|---|---|---|
| DOC-001 | P-100 | Civil | 2026-05-04 | |
| DOC-002 | P-100 | Civil | 2026-05-18 | |
| DOC-003 | P-100 | Electrical | 2026-06-01 | 2026-06-15 |
| DOC-004 | P-100 | Electrical | 2026-06-08 | |
| DOC-005 | P-200 | Civil | 2026-06-10 | |
| DOC-006 | P-200 | Mechanical | 2026-06-12 | 2026-07-10 |
| DOC-007 | P-200 | Mechanical | 2026-06-22 | |
| DOC-008 | P-200 | Civil | 2026-07-06 | |

`document_revisions`

| id | document_code | revision | transmittal_no | issue_date |
|---|---|---|---|---|
| 1 | DOC-001 | A | TR-001 | 2026-05-04 |
| 2 | DOC-002 | A | TR-002 | 2026-05-25 |
| 3 | DOC-001 | B | TR-003 | 2026-06-02 |
| 4 | DOC-003 | A | TR-004 | 2026-06-12 |
| 5 | DOC-004 | A | | |
| 6 | DOC-002 | B | | |
| 7 | DOC-005 | A | TR-005 | 2026-06-10 |

`exemptions`

| id | document_code | status |
|---|---|---|
| 1 | DOC-004 | Requested |
| 2 | DOC-007 | Requested |
| 3 | DOC-007 | Accepted |

## Expected results on 30 June 2026

| Measure | Value | Why |
|---|---|---|
| Documents | 8 | Seven revisions do not change the count |
| Issued | 4 | DOC-001, 002, 003 and 005 |
| To Issue | 4 | DOC-004, 006, 007 and 008 |
| On-Time Rate | 75% | DOC-002 was issued a week late |
| Overdue | 1 | Only DOC-004; DOC-007 is exempt and DOC-006 was reprogrammed |
| Avg Working Days Overdue | 16 | DOC-004, from 9 to 30 June, with no holidays in the period |

## Tools

Power BI · DAX · SQL (MySQL) · Star schema · Row-level security

## Author

Isadora Rodrigues, FP&A & Data Analyst · [LinkedIn](https://www.linkedin.com/in/isadoracsr) · [GitHub](https://github.com/isadoraicsr)
