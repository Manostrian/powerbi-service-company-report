# Power BI Report — Service Company Analytics

*[Ελληνικά](README.el.md)*

A complete Power BI report for a service company, developed as part of my role as a BI Developer at **MDC Stiakakis** and published on the company's website.

**▶ View the live report:** https://app.powerbi.com/view?r=eyJrIjoiYTc1M2E3YzktZTYzOC00YmM2LWFjNjgtMDA4MzNlNWY3NDQ4IiwidCI6ImUxOWZjZTZmLTNmMGMtNDc5OS1iYTg0LTRkMWFlYmNhOGE0MyIsImMiOjh9

> The company and all figures are fictional. The report runs on synthetic data covering three years of operation (2025–2027). This repository is a presentation of the work. The source files belong to MDC Stiakakis and are not included.

![Overview](screenshots/01-overview.png)

---

## Business scenario

A renovation company in Crete that carries out projects for private and business customers. The report shows how a business can monitor its sales, projects, profitability and cash position in one place.

| Item | Value |
|---|---|
| Period | 2025–2027 (3 full years) |
| Projects | 149 (135 completed, 14 in progress) |
| Active customers | 1,000+ |
| Revenue | ≈ €6.8 million |
| Employees (payroll) | 24 |

---

## Report pages

| # | Page | Business question |
|---|---|---|
| 1 | Overview | How is the business doing overall? |
| 2 | Sales | What do we sell, and how is revenue moving month by month? |
| 3 | Sales Analysis | Which services, areas and customer sectors are growing? |
| 4 | Customers | Who are our customers, and how many of them come back? |
| 5 | Projects | Which projects are in progress, and are they delivered on time? |
| 6 | Project Profitability | Which completed projects made money, and which fell below the 30% margin target? |
| 7 | Expenses | Where does the money go: projects, operations or payroll? |
| 8 | P&L | What are the gross margin and EBITDA, compared with last year? |
| 9 | Receivables | How much do customers owe us, and how overdue is it? |
| 10 | Payables | What do we owe, and when does it fall due? |
| — | Project Card *(drillthrough)* | The full picture of a single project |

<table>
<tr>
<td><img src="screenshots/02-profitability.png" alt="Project Profitability"></td>
<td><img src="screenshots/03-accounts.png" alt="Receivables"></td>
</tr>
</table>

---

## Data model

19 tables, with fact tables connected to shared dimensions, plus helper tables that drive the report's interactivity.

```mermaid
flowchart LR
    subgraph Facts
        SI[Sales Invoices]
        SL[Sales Lines]
        RC[Receipts]
        EI[Expense Invoices]
        PM[Payments]
        PR[Payroll]
    end
    subgraph Dimensions
        CAL[Calendar]
        CU[Customers]
        CI[Cities]
        SV[Services]
        PJ[Projects]
        SU[Suppliers]
        EC[Expense Categories]
        PL[P&L Lines]
    end
    SL --> SI
    SL --> SV
    SI --> CU
    SI --> PJ
    SI --> CAL
    RC --> CU
    RC --> CAL
    EI --> SU
    EI --> PJ
    EI --> EC
    EI --> CAL
    PM --> SU
    PM --> CAL
    PR --> EC
    PR --> CAL
    CU --> CI
    EC --> PL
```

**Helper tables** (not related to the model): Theme (light/dark), Ageing Buckets, Due Horizons.

**Inactive relationships**, used only when a calculation needs them: Projects → Customers, Receipts → Sales Invoices, Payments → Expense Invoices.

**189 DAX measures**, organised into 11 display folders: P&L, year-over-year comparison, balances, customers, sales, projects, project profitability, cash, colours, dynamic text and expenses.

---

## Key features

**Analysis**
- P&L statement with drill-down Year → Quarter → Month, and margin KPIs against the previous year
- Receivables and payables balances at the end of any selected period, with ageing analysis and a payment schedule
- Project profitability scatter chart with a 30% target line; projects below target are highlighted in red
- Drillthrough Project Card: value, invoicing, direct cost, margin, suppliers, duration and on-time delivery

**User experience**
- One-click light and dark themes, with colours driven by DAX measures (conditional formatting)
- Filter panel and on-page user guides, built with bookmarks
- Dynamic titles and subtitles that explain each figure in context
- Consistent layout grid across all pages (same margins and 12 px spacing)
- Edited visual interactions, so a click never produces a misleading result on another visual

**Quality**
- Every figure reconciled against the source data and cross-checked between pages
- Model, measures and design decisions fully documented

---

## Selected DAX measures

The model uses Greek table and column names. The comments explain each measure in English.

**Open receivables at the end of the period.** Charged amounts minus the collections on those same invoices, up to the reference date.

```dax
Ανοιχτό Υπόλοιπο Παραστατικών =
VAR R = [Επιλεγμένη Ημερομηνία Αναφοράς]          -- end of the selected period
VAR Invoices =
    CALCULATETABLE (
        VALUES ( 'Παραστατικά Πωλήσεων'[Αρ. Παραστατικού] ),
        'Ημερολόγιο'[Ημερομηνία] <= R
    )
VAR Charged =
    CALCULATE ( SUM ( 'Παραστατικά Πωλήσεων'[Πληρωτέο Ποσό] ), 'Ημερολόγιο'[Ημερομηνία] <= R )
VAR Collected =
    CALCULATE (
        SUM ( 'Εισπράξεις'[Ποσό] ),
        'Εισπράξεις'[Αρ. Παραστατικού] IN Invoices,  -- only collections on these invoices
        'Ημερολόγιο'[Ημερομηνία] <= R
    )
RETURN
    Charged - Collected
```

**Overdue part of the balance.** The same measure, restricted to invoices past their due date.

```dax
Ληξιπρόθεσμο Υπόλοιπο Πελατών =
VAR R = [Επιλεγμένη Ημερομηνία Αναφοράς]
RETURN
    CALCULATE ( [Ανοιχτό Υπόλοιπο Παραστατικών], 'Παραστατικά Πωλήσεων'[Ημερομηνία Λήξης] < R )
```

**Repeat customers.** Customers with invoices in at least two different years up to the end of the period.

```dax
Επαναλαμβανόμενοι Πελάτες =
VAR Telos = MAX ( 'Ημερολόγιο'[Ημερομηνία] )
VAR Plithos =
    COUNTROWS (
        FILTER (
            VALUES ( 'Παραστατικά Πωλήσεων'[Κωδικός Πελάτη] ),
            CALCULATE (
                COUNTROWS ( SUMMARIZE ( 'Παραστατικά Πωλήσεων', 'Ημερολόγιο'[Έτος] ) ),
                REMOVEFILTERS ( 'Ημερολόγιο' ),
                'Ημερολόγιο'[Ημερομηνία] <= Telos
            ) >= 2
        )
    )
RETURN
    IF ( NOT ISBLANK ( [Ενεργοί Πελάτες] ), COALESCE ( Plithos, 0 ) )
```

**P&L matrix.** A single measure returns revenue, cost lines, gross profit or EBITDA, depending on the line type.

```dax
Ποσό Γραμμής =
VAR Typos = SELECTEDVALUE ( 'Γραμμές Αποτελεσμάτων'[Τύπος Γραμμής] )
RETURN
    SWITCH (
        Typos,
        "Έσοδο",     [Έσοδα],                                                          -- revenue
        "Κόστος",    - [Σύνολο Δαπανών],                                               -- cost lines
        "Υποσύνολο", CALCULATE ( [Μικτό Κέρδος], REMOVEFILTERS ( 'Γραμμές Αποτελεσμάτων' ) ),  -- gross profit
        "Σύνολο",    CALCULATE ( [EBITDA], REMOVEFILTERS ( 'Γραμμές Αποτελεσμάτων' ) )         -- EBITDA
    )
```

**Light / dark theme.** Colours are measures, applied to visuals through conditional formatting (fx).

```dax
Επιλεγμένο Θέμα    = SELECTEDVALUE ( 'Θέμα'[Θέμα], "Φωτεινό" )                          -- default: light
Χρ. Φόντο Κάρτας   = IF ( [Επιλεγμένο Θέμα] = "Σκοτεινό", "#1C232B", "#FFFFFF" )        -- card background
Χρ. Περιθωρίου Έργου = IF ( [% Περιθωρίου Έργου] < 0.3, [Χρ. Αρνητικό], [Χρ. Σειρά 1] ) -- red below 30%
```

---

## Tools

Power BI Desktop (PBIP project format) · DAX · Power Query · Bookmarks · Drillthrough · Conditional formatting

---

## Acknowledgements

Many thanks to **Stelios Stiakakis** for his guidance and feedback throughout the project.

© MDC Stiakakis. Report design and source files belong to the company. Published here with permission.
