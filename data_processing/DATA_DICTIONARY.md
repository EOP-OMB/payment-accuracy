# Data Dictionary

This document describes the SQLite database used to build the Payment Accuracy website, and how Payment Integrity survey keys are shown on the site.

**Primary database file**: `data_processing/transformed/transformed_data.db`

The database is created by `data_processing/transform.py`. `data_processing/load.py` reads it, using the yearly query map in `data_processing/load_tools/query.py`, and writes the pages under `website/`.

Dollar amounts in Payment Integrity reporting extracts are in millions of dollars unless a column description says otherwise. Rate columns on the aggregated tables are percentages.

## Database Overview

The database holds:

- Program, agency, and government-wide payment integrity amounts
- Agency and program survey answers, including the extracts used for congressional reports
- Payment recovery, confirmed fraud, root-cause, and PIIA compliance results
- Risk-assessment results, eligibility themes, scorecard links, and assistance-listing crosswalks

Most tables are loaded directly from Payment Integrity CSV extracts. They have no declared primary keys or foreign keys. A few tables and views are created in SQL after the extracts are loaded. Empty cells in the extracts are stored as NULL.

## Tables

### all_programs_data

Program-year payment integrity amounts as reported in Payment Integrity data.

| Column Name | Data Type | Description |
|------------|-----------|-------------|
| Agency | TEXT | Agency acronym |
| Program_Name | TEXT | Program name |
| Fiscal_Year | INTEGER | Fiscal year of the estimate |
| Month_and_Year_start__date_for_data | TEXT | Start month and year of the reporting period |
| Month_and_Year_end__date_for_data | TEXT | End month and year of the reporting period |
| CY_Confidence_Level_% | TEXT | Confidence level of the current-year estimate |
| CY_Margin__of_Error_+/- | TEXT | Margin of error of the current-year estimate |
| Outlays_($M) | REAL | Program outlays, in millions of dollars |
| IP_Amount_($M) | REAL | Improper payment amount, in millions of dollars |
| CY_Over-payment_$ | REAL | Current-year overpayment amount, in millions of dollars |
| CY_Under-payment_$ | REAL | Current-year underpayment amount, in millions of dollars |
| CY_Unknown_Payments_$ | REAL | Current-year unknown payment amount, in millions of dollars |
| CY_Technically_Improper__due_to_Statute_or_Reg_$ | REAL | Technically improper payments, in millions of dollars |
| CY_Overpayment_Rate | REAL | Overpayment rate as reported in the extract |
| CY_Under_payment_Rate | REAL | Underpayment rate as reported in the extract |
| CY_Unknown_Payments_Rate | REAL | Unknown-payment rate as reported in the extract |
| CY_Technically_Improper_due_to_Statute_or_Reg_Rate | REAL | Technically improper rate as reported in the extract |
| IP_Rate | REAL | Improper payment rate as a ratio. The aggregation table converts this to a percentage |
| IP_Unknown_Amount_($M) | REAL | Combined improper and unknown payment amount, in millions of dollars |
| IP_Unknown_Rate | REAL | Combined improper and unknown payment rate |
| IP_Unknown_Target_Rate | REAL | Reduction target rate for improper and unknown payments |
| Outlays_Current_Year+1_Amount | REAL | Estimated outlays for the following fiscal year, in millions of dollars |
| Unknown_Curent_Year+1_Amount | REAL | Estimated unknown payments for the following fiscal year, in millions of dollars. The column name omits the second "r" in "Current" |
| IP_Current_Year+1_Amount | REAL | Estimated improper payments for the following fiscal year, in millions of dollars |
| IP_Unknown_Current_Year+1_Rate | REAL | Estimated combined improper and unknown rate for the following fiscal year |
| ROW_NUM | INTEGER | Row number from the extract |

**Source**: Payment Integrity data, `data_processing/extracted/MY_OMB_ImproperPayment_Payment_Accuracy_All_Program_vw.csv`

---

### all_programs_data_aggregation

One row per agency, program, and fiscal year. Amounts are coerced to numbers (missing amounts become 0). Rates are stored as percentages.

| Column Name | Data Type | Description |
|------------|-----------|-------------|
| Agency | VARCHAR(20) | Agency acronym |
| Fiscal_Year | INT | Fiscal year |
| Program_Name | VARCHAR(100) | Program name |
| Start_Date | TEXT | Reporting-period start, from `Month_and_Year_start__date_for_data` |
| End_Date | TEXT | Reporting-period end, from `Month_and_Year_end__date_for_data` |
| CY_Confidence_Level | TEXT | Confidence level |
| CY_Margin_of_Error | TEXT | Margin of error |
| Outlays | DECIMAL(15,5) | Outlays, in millions of dollars |
| IP_Amount | DECIMAL(15,5) | Improper payment amount, in millions of dollars |
| CY_Overpayment_Amount | DECIMAL(15,5) | Overpayment amount, in millions of dollars |
| CY_Underpayment_Amount | DECIMAL(15,5) | Underpayment amount, in millions of dollars |
| CY_Technically_Improper_Amount | DECIMAL(15,5) | Technically improper amount, in millions of dollars |
| CY_Unknown_Payments | DECIMAL(15,5) | Unknown payment amount, in millions of dollars |
| IP_Rate | DECIMAL(15,5) | Improper payment rate as a percentage (`100 * IP_Rate` from the source) |
| Unknown_Payments_Rate | DECIMAL(15,5) | Unknown payments as a percentage of outlays |
| Payment_Accuracy_Rate | DECIMAL(15,5) | `100` minus the improper percentage minus the unknown percentage |
| Susceptible_Program | INT | 1 when the program is in Phase 2 on `principal_table_columns` for that year |
| High_Priority_Program | INT | 1 when survey key `cyp19` is `yes` for that program and year |
| Confirmed_Fraud | INT | Confirmed fraud amount joined from `payment_confirmed_fraud`, in millions of dollars |
| Phase_2_Program | INT | 1 when `principal_table_columns` has `Column_names = app3_1` and reporting phase `Phase 2` |
| Outlays_Current_Year+1_Amount | DECIMAL(15,5) | Following-year outlay estimate, in millions of dollars |
| IP_Current_Year+1_Amount | DECIMAL(15,5) | Following-year improper payment estimate, in millions of dollars |
| Unknown_Curent_Year+1_Amount | DECIMAL(15,5) | Following-year unknown payment estimate, in millions of dollars |
| IP_Unknown_Current_Year+1_Rate | DECIMAL(15,5) | Following-year combined improper and unknown rate |
| IP_Unknown_Target_Rate | DECIMAL(15,5) | Reduction target rate |

**Source**: Built in `transform.py` from `all_programs_data`, `principal_table_columns`, `program_data_raw`, and `payment_confirmed_fraud`.

**Notes**:

- This table supplies the home page, the agencies-and-programs table, agency rate charts, and program estimate charts.
- A program is included in `significant_or_high_priority_programs` when `High_Priority_Program` or `Phase_2_Program` is 1 for a year the site still displays.

---

### all_agencies_data_aggregation

Agency-year totals of the program amounts in `all_programs_data`. A program row is included when outlays are present.

| Column Name | Data Type | Description |
|------------|-----------|-------------|
| Agency | TEXT | Agency acronym |
| Agency_Name | TEXT | Display name from `ip_agency_pocs` |
| Fiscal_Year | INT | Fiscal year |
| High_Priority_Programs | INT | Count of high-priority programs |
| CY_Overpayment_Amount | DECIMAL(15,5) | Sum of overpayments, in millions of dollars |
| CY_Underpayment_Amount | DECIMAL(15,5) | Sum of underpayments, in millions of dollars |
| CY_Technically_Improper_Amount | DECIMAL(15,5) | Sum of technically improper payments, in millions of dollars |
| IP_Amount | DECIMAL(15,5) | Sum of improper payments, in millions of dollars |
| CY_Unknown_Payments | DECIMAL(15,5) | Sum of unknown payments, in millions of dollars |
| Outlays | DECIMAL(15,5) | Sum of outlays, in millions of dollars |
| Improper_Payments_Rate | DECIMAL(15,5) | Improper payments as a percentage of outlays |
| Unknown_Payments_Rate | DECIMAL(15,5) | Unknown payments as a percentage of outlays |
| Payment_Accuracy_Rate | DECIMAL(15,5) | `100` minus the improper percentage minus the unknown percentage |
| Num_Programs | INT | Count of programs in `program_compliance` for the agency and year |
| Susceptible_Programs | INT | Count of programs flagged susceptible in `all_programs_data_aggregation` |
| Confirmed_Fraud | INT | Agency-level confirmed fraud from `payment_confirmed_fraud` where the program or activity is blank, in millions of dollars |

**Source**: Built in `transform.py`.

---

### agency_data_raw

Agency survey answers in key-value form. Agency pages read this table through `AGENCY_SURVEY_KEY_AGNOSTIC`.

| Column Name | Data Type | Description |
|------------|-----------|-------------|
| agency | TEXT | Agency acronym |
| Key | TEXT | Survey key. Comparisons on the site are case-insensitive |
| Title | TEXT | Question text stored with the extract |
| value | TEXT | Answer. Numeric answers are still stored as text |
| Fiscal_Year | INTEGER | Fiscal year of the answer |

**Source**: Payment Integrity data, `data_processing/extracted/MY_OMB_ImproperPayment_PaymentAccuracy_AgencyData_raw_vw.csv`

---

### congressional_reports

Agency survey answers used for congressional reports. Same columns as `agency_data_raw`. The two extracts are not identical: some keys are only in one of them.

| Column Name | Data Type | Description |
|------------|-----------|-------------|
| agency | TEXT | Agency acronym |
| Key | TEXT | Survey key |
| Title | TEXT | Question text stored with the extract |
| value | TEXT | Answer |
| Fiscal_Year | INTEGER | Fiscal year |

**Source**: Payment Integrity data, `data_processing/extracted/MY_OMB_ImproperPayment_PaymentAccuracy_AgencyData_raw_vw-Congressional.csv`

---

### program_data_raw

Program survey answers in key-value form.

| Column Name | Data Type | Description |
|------------|-----------|-------------|
| agency | TEXT | Agency acronym |
| Program Name | TEXT | Program name. The space is part of the column name |
| key | TEXT | Survey key |
| value | TEXT | Answer |
| title | TEXT | Question text stored with the extract |
| Fiscal_Year | INTEGER | Fiscal year |

**Source**: Payment Integrity data, `data_processing/extracted/MY_OMB_ImproperPayment_PaymentAccuracy_ProgramData_raw_vw.csv`

**Notes**: While loading, bracketed codes such as `[atp4]` are removed from answers to `cyp30_dit1_19`.

---

### congressional_reports_program

Program survey answers used for congressional reports and for the government-wide improper payment report. Same columns as `program_data_raw`.

| Column Name | Data Type | Description |
|------------|-----------|-------------|
| agency | TEXT | Agency acronym |
| Program Name | TEXT | Program name |
| key | TEXT | Survey key |
| value | TEXT | Answer |
| title | TEXT | Question text stored with the extract |
| Fiscal_Year | INTEGER | Fiscal year |

**Source**: Payment Integrity data, `data_processing/extracted/MY_OMB_ImproperPayment_PaymentAccuracy_ProgramData_raw_vw-Congressional.csv`

**Notes**: Bracketed codes are removed from mitigation-strategy answers (`cyp21_app1_8`, `cyp5_app1_8`, `cyp6_app1_8`, `cyp7_app1_8`, `cyp6_atp1_8`, `cyp5_atp1_8`, `cyp21_atp1_8`, `cyp7_atp1_8`) before they are stored.

---

### principal_table_columns

Program survey answers in a column-oriented extract. Program pages read most narrative and amount keys from this table. The survey key is `Column_names`.

| Column Name | Data Type | Description |
|------------|-----------|-------------|
| Fiscal_Year | INTEGER | Fiscal year |
| Agency | TEXT | Agency acronym |
| Program_Name | TEXT | Program name |
| Column_names | TEXT | Survey key |
| Column_values | TEXT | Answer |
| Question | TEXT | Question text |
| Section | TEXT | Survey section |
| Reporting_Phases_Current_FY | TEXT | Reporting phase, such as `Phase 2` |

**Source**: Payment Integrity data, `data_processing/extracted/MY_OMB_ImproperPayment_Payment_Accuracy_Principal_Table_Columns_vw.csv`

**Notes**: Bracketed codes are removed from selected mitigation answers during load. Unknown-payment mitigation answers (`cyp7_atp1_8`, `cyp7_app1_8`) are also rewritten into a comma-separated list.

---

### mitigation_strategies

Selected corrective-action types for a program, one selected value per row. Program pages use these rows for the mitigation lists on overpayment, underpayment, technically improper, and unknown-payment sections.

| Column Name | Data Type | Description |
|------------|-----------|-------------|
| Fiscal_Year | INTEGER | Fiscal year |
| Agency | TEXT | Agency acronym |
| Program_Name | TEXT | Program name |
| Column_names | TEXT | Survey key, such as `cyp21_atp1_8` or `cyp5_app1_8` |
| Multiselect_Text | TEXT | Selected action label, with bracketed codes removed |
| Question | TEXT | Question text |
| Section | TEXT | Survey section |
| Reporting_Phases_Current_FY | TEXT | Reporting phase |

**Source**: Payment Integrity data, `data_processing/extracted/MY_OMB_ImproperPayment_Mitigation_Strategies_vw.csv`

---

### payment_recovery_details

Unpivoted recovery amounts. These labels are recovery measures, not the agency survey keys in `agency_data_raw`.

| Column Name | Data Type | Description |
|------------|-----------|-------------|
| Agency | TEXT | Agency acronym |
| Program_Name | TEXT | Program name. Blank on the agency-total rows used from FY2022 forward |
| Fiscal_Year | INTEGER | Fiscal year |
| key | TEXT | Recovery measure name |
| value | REAL | Amount or rate |

**Source**: Payment Integrity data, `data_processing/extracted/MY_OMB_ImproperPayment_Payment_Recovery_Details_unpivotted_vw.csv`

**Notes**: Agency pages show a fixed set of these measures under Recovery information. FY2019–FY2021 sum rows that have a program name. FY2022 and later sum the rows whose program name is blank. The measures shown are:

- OP Amt Identified outside of Payment Recapture Audits
- OP Amt Recapture outside of Payment Recapture Audits
- OP Amt Identified through Payment Recapture Audits
- OP Amt Recaptured through Payment Recapture Audits
- OP Next FY Recapture Rate Target through Payment Recapture Audit
- Aging of Outstanding OP Identified Amt 0 - 6 months
- Aging of Outstanding OP Identified Amt 6 months to 1 year
- Aging of Outstanding OP Identified determined not collectable
- Total Overpayment Amount Recovered
- Total Overpayment Amount Identified
- Recovery Audit Amount Outstanding Rate

Other keys in this table, including disposition-of-funds labels and amounts outstanding over one year, are loaded and are not placed on the page.

---

### payment_confirmed_fraud

Confirmed fraud amounts.

| Column Name | Data Type | Description |
|------------|-----------|-------------|
| Agency | TEXT | Agency acronym |
| Program_or_Activity | TEXT | Program or activity. Blank rows are the agency total used by `all_agencies_data_aggregation` |
| Confirmed_Fraud | REAL | Confirmed fraud, in millions of dollars |
| Fiscal_Year | INTEGER | Fiscal year, stored as an integer |

**Source**: Payment Integrity data, `data_processing/extracted/MY_OMB_ImproperPayment_Payment_Confirmed_Fraud_vw.csv`

**Notes**: On an agency page, survey key `fra5` replaces this amount when the agency answered `fra5`.

---

### program_compliance

PIIA compliance results by program for later reporting years. Each `pcp*` column is a yes/no result. `Yes` means compliant.

| Column Name | Data Type | Description |
|------------|-----------|-------------|
| Fiscal_Year | INTEGER | Fiscal year |
| Agency | TEXT | Agency acronym |
| Program_Name | TEXT | Program name |
| Agency_Compliance | TEXT | Agency compliance status when present |
| pcp12_1 | TEXT | Consecutive years of noncompliance, when present |
| pcp01_1 | TEXT | Overall compliance |
| pcp2_2 | TEXT | Criterion 1a. Payment integrity information published with the annual financial statement |
| pcp3_2 | TEXT | Criterion 1b. Annual financial statement and accompanying materials posted on the agency website |
| pcp4_2 | TEXT | Criterion 2a. Risk assessment conducted at least once in the last three years |
| pcp5_2 | TEXT | Criterion 2b. Adequate conclusion on whether improper and unknown payments are above the statutory threshold |
| pcp6_2 | TEXT | Criterion 3. Improper and unknown payment estimates published |
| pcp7_2 | TEXT | Criterion 4. Corrective action plans published |
| pcp8_2 | TEXT | Criterion 5a. Reduction target published |
| pcp9_2 | TEXT | Criterion 5b. Demonstrated improvement or a tolerable rate |
| pcp10_2 | TEXT | Criterion 5c. Plan to meet the reduction target |
| pcp11_2 | TEXT | Criterion 6. Improper payment estimate below 10 percent |

**Source**: Payment Integrity data, `data_processing/extracted/MY_OMB_ImproperPayment_Payment_Program_Compliance_vw.csv`

**Notes**: Agency pages use this table for FY2023 and FY2024. FY2025 and FY2026 still query it, and the compliance section is hidden. FY2019–FY2022 use `pcp01` and `pcp2` through `pcp11` from `program_data_raw` instead. Those earlier answers use the words `Compliant` and `Non-compliant`.

---

### recovery_amounts

Agency recovery totals used for the identification-and-recovery chart on agency pages.

| Column Name | Data Type | Description |
|------------|-----------|-------------|
| Agency | TEXT | Agency acronym |
| Fiscal_Year | INTEGER | Fiscal year, stored as an integer |
| Overpayment_Amount_Identified_For_Recapture_($M) | REAL | Overpayments identified for recapture, in millions of dollars |
| Overpayment_Amount_Recovered_($M) | REAL | Overpayments recovered, in millions of dollars |
| Recovery_Rate | REAL | Recovered amount divided by identified amount, as a ratio |

**Source**: Payment Integrity data, `data_processing/extracted/MY_OMB_ImproperPayment_Payment_Accuracy_Rate_and_Amt_of_Recovery_vw.csv`

---

### ip_root_causes

Root-cause dollar amounts by payment type. Program pages show the cause categories that have an amount.

| Column Name | Data Type | Description |
|------------|-----------|-------------|
| Agency | TEXT | Agency acronym |
| Program_Name | TEXT | Program name |
| Fiscal_Year | INTEGER | Fiscal year, stored as an integer |
| Payment_Type | TEXT | One of `Overpayments within agency control`, `Overpayments outside agency control`, `Underpayments`, or `Unknown` |
| Program_Design_or_Structural_Issue | REAL | Amount attributed to program design or a structural issue |
| Inability_to_Authenticate_Eligibility | REAL | Amount attributed to inability to authenticate eligibility |
| Inability_to_Authenticate_Eligibility:_Inability_to_Access_Data | REAL | Amount where the needed data could not be accessed |
| Inability_to_Authenticate_Eligibility:_Data_Needed_Does_Not_Exis | REAL | Amount where the needed data does not exist. The column name is truncated in the extract |
| Insufficient_Documentation_to_Determine | REAL | Unknown payments that could not be classified because documentation was insufficient |
| Failure_to_Access_Data | REAL | Amount where available data was not accessed |
| Address_Location | REAL | Amount tied to address or location |
| Contractor_or_Provider_Status | REAL | Amount tied to contractor or provider status |
| Financial | REAL | Amount tied to financial eligibility |

**Source**: Payment Integrity data, `data_processing/extracted/MY_OMB_ImproperPayment_Payment_IP_Root_Causes_vw.csv`

---

### survey_root_cause

Quarterly high-priority program descriptions. The program index uses the first root-cause description for the latest quarterly survey.

| Column Name | Data Type | Description |
|------------|-----------|-------------|
| End Date | TEXT | Response end date |
| Recorded Date | TEXT | Date the response was recorded |
| Agency | TEXT | Agency text as submitted. It is not a reliable join key |
| Program Name | TEXT | Program name. This is the join key to program pages |
| Please provide a brief 1-2 sentence high level description of yo | TEXT | Short program description. The column name is truncated in the extract |
| RootCauseNumber | TEXT | Root-cause slot. The site uses `Please choose Root Cause 1.` |
| RootCause | TEXT | Root-cause category |
| RootCauseDescription | TEXT | Root-cause description |
| RootCauseValue | TEXT | Root-cause amount or value |
| MitigationStrategy | TEXT | Mitigation strategy |
| AnticipatedImpactMitigation | TEXT | Anticipated impact |
| Provide a detailed description of the actions taken and planned | TEXT | Narrative of actions taken and planned. The column name is truncated in the extract |
| Quarter Year | TEXT | Quarter label, such as `Q4 2026` |

**Source**: Payment Integrity data, `data_processing/extracted/KPI_ImproperPaymentSurveyRootCause_vw_IP.csv`

---

### fy25_risks

Program risk-assessment results shown on agency pages.

| Column Name | Data Type | Description |
|------------|-----------|-------------|
| Agency | TEXT | Agency acronym |
| Fiscal_Year | INTEGER | Fiscal year of the website reporting period |
| Program_Name | TEXT | Program name |
| Fiscal_Year_Last_Conducted | TEXT | Fiscal year the assessment was last conducted. Stored as text so values are not coerced to numbers |
| Susceptible | TEXT | Whether the program was found susceptible to significant improper payments. The site shows `Yes` or `No` |

**Source**: Payment Integrity data, `data_processing/extracted/Risk_Assessment_FULL_FY25.csv`

---

### risks_methodology_changed

Programs whose risk-assessment methodology changed. A matching row sets `MethodologyChanged` to 1 on the agency risk table.

| Column Name | Data Type | Description |
|------------|-----------|-------------|
| Agency | TEXT | Agency acronym |
| Program_Name | TEXT | Program name |
| Fiscal_Year | INTEGER | Fiscal year |

**Source**: Payment Integrity data, `data_processing/extracted/RiskAssessmentMethodologyChanges.csv`

---

### eligibility_themes

Lookup from an eligibility survey-key prefix to a theme name.

| Column Name | Data Type | Description |
|------------|-----------|-------------|
| key | TEXT | Prefix such as `dit1` |
| theme | TEXT | Theme name, such as `Address/Location` or `Financial` |

**Source**: `data_processing/extracted/Eligibility_Themes.csv`

Themes in the file: Address/Location (`dit1`), Affiliation (`dit2`), Age (`dit3`), Citizenship (`dit4`), Contractor or Provider Status (`dit5`), Deceased (`dit6`), Dependency (`dit7`), Education (`dit8`), Identity (`dit9`), Marital Status (`dit10`), Military Status (`dit11`), Prisoner Status (`dit12`), Receiving Benefits from Other Sources (`dit13`), Residency (`dit14`), Employment (`dit15`), Financial (`dit16`), Household Size (`dit17`), Medical Status (`dit18`).

---

### eligibility_themes_descriptions

Public description of each eligibility theme, shown beside theme amounts on program pages.

| Column Name | Data Type | Description |
|------------|-----------|-------------|
| theme | TEXT | Theme name |
| description | TEXT | Description of the information the theme covers |

**Source**: `data_processing/extracted/Eligibility_Themes_Descriptions.csv`

---

### actions_date_mapping

Pairs a corrective-action narrative key with its completion-date key and action type. Used by the program-page actions table through FY2024.

| Column Name | Data Type | Description |
|------------|-----------|-------------|
| Planned | INTEGER | 1 for a planned action (`app*`), 0 for an action taken (`atp*`) |
| Type | TEXT | Action type: Automation, Behavioral/Psych Influence, Training, Change Process, Cross Enterprise Sharing, Audit, Predictive Analytics, or Statutory Change |
| Action | TEXT | Narrative survey key, such as `app1_1` or `atp1_1` |
| Date | TEXT | Companion survey key that holds the completion date, such as `app9` or `atp9` |

**Source**: `data_processing/extracted/ActionsDateMapping.csv`

---

### ip_agency_pocs

Agency acronyms and display names. Despite the file name, the website uses this table as the agency-name lookup.

| Column Name | Data Type | Description |
|------------|-----------|-------------|
| Agency_Acronym | TEXT | Agency acronym used throughout the database |
| Agency_Name | TEXT | Name shown on the website |
| Fiscal_Year | INTEGER | Fiscal year on the source row. The name lookup does not filter on this column |

**Source**: `data_processing/extracted/IP_Agency_POCs.csv`

---

### program_to_aln

Crosswalk from a payment-integrity program to an Assistance Listing number.

| Column Name | Data Type | Description |
|------------|-----------|-------------|
| Agency | TEXT | Agency acronym |
| Program Name | TEXT | Payment-integrity program name |
| Assistance Listing Number | TEXT | Assistance Listing number, including `TC.*` and `IN.*` identifiers that are not SAM.gov listings |

**Source**: `data_processing/extracted/FPIMapping.csv`

**Notes**: Duplicate rows are dropped on load. The same crosswalk is written back out to `website/assets/files/improper-payment-program-mapping.csv`.

---

### active_alns

Assistance Listing numbers that are active. Program pages link to an Assistance Listing only when the number is in this table, or when it starts with `TC.` or `IN.`.

| Column Name | Data Type | Constraints | Description |
|------------|-----------|-------------|-------------|
| aln | VARCHAR(10) | PRIMARY KEY | Active Assistance Listing number |

**Source**: Active assistance listings published by SAM.gov.

---

### program_scorecard_links

Links to quarterly payment-integrity scorecards.

| Column Name | Data Type | Description |
|------------|-----------|-------------|
| QuarterYear | TEXT | Label such as `Q1 2021` |
| Quarter | INTEGER | Quarter number |
| Year | INTEGER | Year |
| Program_Name | TEXT | Program name |
| Link | TEXT | Path under `website/` to the scorecard file |
| Filename | TEXT | Scorecard file name |

**Source**: `data_processing/extracted/Program_Scorecard_Links.csv`. Files themselves are under `website/assets/scorecards/`.

---

## Views

### government_wide_data_aggregation

Government-wide totals by fiscal year, summed from `all_programs_data`.

| Column Name | Data Type | Description |
|------------|-----------|-------------|
| Fiscal_Year | INTEGER | Fiscal year |
| IP_Amount | REAL | Sum of improper payments, in millions of dollars |
| CY_Unknown_Payments | REAL | Sum of unknown payments, in millions of dollars |
| Outlays | REAL | Sum of outlays, in millions of dollars |
| Improper_Payments_Rate | REAL | Improper payments as a percentage of outlays |
| Unknown_Payments_Rate | REAL | Unknown payments as a percentage of outlays |
| Payment_Accuracy_Rate | REAL | `100` minus the improper percentage minus the unknown percentage |

The home page charts use this view for the years configured in `data_processing/config.py`.

---

### significant_or_high_priority_programs

Distinct agency and program pairs that have a program page. A pair qualifies when, in a displayed fiscal year, any of these is true:

- `all_programs_data_aggregation.High_Priority_Program` is 1 or `Phase_2_Program` is 1
- `program_data_raw` key `cyp19` is `yes`
- `principal_table_columns.Reporting_Phases_Current_FY` is `Phase 2`

| Column Name | Data Type | Description |
|------------|-----------|-------------|
| Agency | TEXT | Agency acronym |
| Program_Name | TEXT | Program name |

---

### all_agencies_years

Every agency and fiscal year that appears in any loaded payment-integrity table, with a display name.

| Column Name | Data Type | Description |
|------------|-----------|-------------|
| Agency | TEXT | Agency acronym |
| Fiscal_Year | INTEGER | Fiscal year |
| Agency_Name | TEXT | Name from `ip_agency_pocs`, or the acronym when no name is available |

---

### Congressional report views

These views reshape `congressional_reports` and `congressional_reports_program` into the columns the report pages read. Which view is used for a fiscal year is set by `CONGRESSIONAL_REPORTS_YEAR_TO_VIEW_MAPPING` in `data_processing/config.py`.

Agency views (`congressional_report_1_2024`, `congressional_report_1_2025`, `congressional_report_2_2024`, `congressional_report_2_2025`, `congressional_report_5_2024`, `congressional_report_5_2025`, `congressional_report_7_2024`, `congressional_report_8_2024`):

| Column Name | Data Type | Description |
|------------|-----------|-------------|
| Agency | TEXT | Agency acronym |
| Fiscal_Year | INTEGER | Fiscal year |
| Key | TEXT | Survey key |
| Question | TEXT | Question title from the extract |
| Answer | TEXT | Answer. For `arp4_1`, the answer is set to NULL when `arp4` is NULL |

Program views (`congressional_report_2_2024_programs`, `congressional_report_2_2025_programs`, `congressional_report_3_2024_programs`, `congressional_report_4_2024_programs`, `congressional_report_4_2025_programs`) add `Program_Name`. Report 2 program views keep only programs with `High_Priority_Program = 1`.

FY2023 and FY2024 use the views whose names end in `_2024`. FY2025 and FY2026 use the views whose names end in `_2025`, except reports 3, 7, and 8, which keep the 2024 view. The keys each view keeps are listed with the survey keys below.

`raa8_1` is included in `congressional_report_1_2025` and is not in the report field list, so it is not printed.

---

## Survey Keys

Survey answers are stored by key. The question text published with each key is in the questionnaire workbooks under `website/assets/files/`:

- `Agency Questionnaire Data Export <year>.xlsx`
- `Program Questionnaire Data Export <year>.xlsx`

In those workbooks the second row is the key and the third row is the question. Titles below use that question text. Wording that only adds "(Response Required)" or changes spacing is not repeated. Wording that changes what the key means is called out.

A key can be read differently in different years. `data_processing/load_tools/query.py` maps each fiscal year from 2019 through 2026 to the SQL file `data_processing/load.py` runs. Keys are matched without regard to case.

Agency keys come from `agency_data_raw` and `congressional_reports`. Program keys come from `program_data_raw` and `congressional_reports_program`. Program pages also read the same style of key from `principal_table_columns.Column_names`. Those keys are included when the page uses them.

Dollar survey answers are millions of dollars.

### Where the yearly queries diverge

| Query | Years | What changes |
|-------|-------|----------------|
| Actions taken on the program page | 2019–2024 use the actions query. 2025–2026 return no rows | The actions table is omitted for FY2025 and FY2026. `atpapp30_1` carries the narrative instead |
| Payment recovery detail rows | 2019–2021 sum program rows. 2022–2026 sum agency-total rows | Same measure names, different grain |
| PIIA compliance on the agency page | 2019–2022 read `program_data_raw`. 2023–2024 read `program_compliance` and show the section. 2025–2026 read `program_compliance` and hide the section | Answer vocabulary changes from Compliant / Non-compliant to Yes / No |
| Government-wide improper payment statistics | 2022–2024 use the 2022 query. 2025–2026 use the 2025 query | The reduction target uses next-year outlays (`cyp16`) through FY2024, and current-year outlays (`cyp1`) from FY2025 |
| Programs left off the site as "did not report" | 2019–2021 drop a program year with no outlays. 2022 also requires a blank `pro1`. 2023–2026 do not drop years | |
| Congressional report key lists | 2023–2024 share one list. 2025–2026 share another | See the report tables below |
| Agency survey key names on agency pages | 2019–2026 | The name map does not change. Individual keys still enter and leave the extracts |

### Agency pages

`load.py` copies each mapped agency answer onto the agency page. The Recovery information and Supplemental Information sections use these keys. `ara2` is not printed; an answer of `No` can hide the recovery-audit narrative.

| Key | Question | Use on the site |
|-----|----------|-----------------|
| exs1 | Provide an executive summary of the payment integrity activities and results for the agency for this reporting period. | Opening summary on the agency page |
| fra5 | Dollar amount of confirmed fraud for the agency. | Replaces the confirmed-fraud amount from `payment_confirmed_fraud` when answered |
| agy1 | Optional additional agency-level payment integrity information. | Supplemental Information |
| raa8 | Have any substantial changes been made to the improper payment risk assessment methodologies? | Shown with the risk-assessment table as "substantial changes made" |
| raa9 | Optional additional information about the risk assessments. | Shown with the risk-assessment table. Present for FY2023 and FY2024 |
| arp18 | Optional additional information about agency recoveries. | Recovery information narrative. Present for FY2022–FY2024 |
| arp17 | Conditions giving rise to overpayments identified in recovery audits, and how those conditions are being resolved. | Recovery information. Earlier years |
| arp17_1 | Conditions giving rise to improper payments identified in recovery audits, how those conditions are being resolved, and the methods used to recover them. | Recovery information from FY2025. Also the methods narrative on congressional reports 2 and 5 |
| ara2 | Did the agency conduct any recovery audits? | Controls whether recovery-audit text is shown. The yes/no answer itself is not printed |
| ara2_1 | Methods used to recover improper payments identified in recovery audits. | Recovery information, and congressional reports 2 and 5 for FY2023–FY2024 |
| ara2_2 | Justification that improper payments identified in recovery audits are not collectable. | Recovery information and congressional report 5 |
| ara2_3 | Justification that recovery audits are not cost-effective for certain programs. | Recovery information and congressional report 5 |
| ara2_3_2 | Names of programs for which recovery audits are not cost-effective. | Recovery information. Present for FY2022–FY2024 |
| arp5 | Total overpayments identified through the recovery audit this period but not recovered. | Recovery information aging section, and congressional report 5 |
| dis1 | How recovered amounts have been used. | Recovery information from FY2025, and congressional report 5 from FY2025. Through FY2024, disposition is reported with `arp7`–`arp12` instead |
| dpa1 | Does the agency use Do Not Pay? Through FY2024 the question says "Do Not Pay Initiative." From FY2025 it says "Do Not Pay Working System operated by the Department of the Treasury." | Agency supplemental information, and the government-wide Do Not Pay report |
| dpa2 | Has Do Not Pay reduced or prevented improper payments? The Initiative / Working System wording changes in FY2025, same as `dpa1`. | Agency page sentence, and the government-wide Do Not Pay report |
| dpa3 | How frequently the agency identified incorrect information in Do Not Pay. The Initiative / Working System wording changes in FY2025. An answer that the agency did not identify incorrect information is counted separately on the government-wide report | Agency page and the government-wide Do Not Pay report |
| dpa4 | How frequently corrections are made to incorrect Do Not Pay information. | Agency page, when `dpa3` says incorrect information was found. Present in the FY2021 extract |
| dpa5 | Narrative on the agency's use of Do Not Pay and whether it reduced improper payments or awards. The Initiative / Working System wording changes in FY2025. | Agency page and the narrative list on the government-wide Do Not Pay report |
| com1 | Compliance status in the most recent OIG PIIA review (`Compliant` or `Non-Compliant`). | Agency page. Also the status line on congressional reports 7 and 8, and the compliance list on the government-wide improper payment report. Reports 7 and 8 only keep agencies whose answer starts with "NON" |
| pcp12_1 | Consecutive years the agency has been non-compliant. | Agency page when `com1` is non-compliant. Present for FY2023 and FY2024 |
| pcp14 | OIG recommendations to further reduce improper and unknown payments. | Agency page. Present for FY2023 and FY2024 |
| cap3 | Name and title of the official accountable for PIIA compliance. | Agency page and congressional report 7 |
| cap4 | Incentives and consequences in that official's performance agreement. | Agency page and congressional report 7 |
| cap5 | OIG conclusions and the actions and milestones planned to reach compliance. | Agency page and congressional reports 7 and 8 |

### Congressional reports, agency keys

Reports are published at `/resources/congressional-reports`. Report names:

| Report | Name |
|--------|------|
| 1 | Annual Risk Assessment Report |
| 2 | Agency Annual High-Priority Program Report |
| 5 | Annual Report on Actions to Recover Improper Payments Identified in a Recovery Audit |
| 6 | OMB Government Wide Improper Payment Report |
| 7 | Agency Compliance Plan |
| 8 | Agency Noncompliance Report |
| 9 | OMB Do Not Pay Working System Report |

Keys already described on agency pages are not repeated except where the report uses a different key or a different year.

**Report 1.** FY2023–FY2026.

| Key | Question | Use |
|-----|----------|-----|
| raa6_1 | Did the agency perform improper payment risk assessments for Phase 1 programs? | Printed answer |
| raa6_2 | Phase 1 programs that performed a risk assessment. | Printed as a list |
| raa7_1 | Did any assessment find a program likely to be susceptible to significant improper payments? | Printed answer |
| raa7_2 | Programs identified by those assessments. Through FY2024 the question says programs that "were prone to have significant Improper Payments." From FY2025 it says programs that "may be susceptible to significant improper payments." | Printed as a list |
| raa8 | Have substantial methodology changes been made? | Printed answer. Also on the agency page |
| raa8_1 | Programs whose methodology changed. | Selected for FY2025 and FY2026 and not printed, because it is not in the report field list |

**Report 5, amounts.** FY2023–FY2026 unless noted.

| Key | Question | Use |
|-----|----------|-----|
| arp6 | Overpayments recovered through recovery audits. | "Overpayment Amount Recovered" |
| arp3_1 | Recovery rate of overpayments identified through recovery audits. | Shown as a percentage beside `arp6` |
| arp7 | Recovered amounts used to administer recovery audits and activities. | Disposition line, FY2023–FY2024 |
| arp8 | Recovered amounts used for a financial management improvement program. | Disposition line, FY2023–FY2024 |
| arp9 | Recovered amounts used for the original purpose. | Disposition line, FY2023–FY2024 |
| arp10 | Recovered amounts used for Inspector General activities. | Disposition line, FY2023–FY2024 |
| arp11 | Recovered amounts returned to Treasury. | Disposition line, FY2023–FY2024 |
| arp12 | Recovered amounts returned to the original account. | Disposition line, FY2023–FY2024 |
| arp5_1 | Rate of overpayments identified through the recovery audit and not recovered. | Shown as a percentage beside `arp5` |
| arp14 | Amount still outstanding between 0 and 6 months. | The report labels this line "0 to 6 Months Outstanding" in every year it is shown |
| arp15 | Amount outstanding more than 6 months and less than one year. | "6 to 12 Months Outstanding" |
| arp4 | Overpayments identified in a recovery audit that were determined not collectable. | "Overpayment Amount Determined to Not Be Collectible" |
| arp4_1 | Rate of that not-collectable amount. Blank when `arp4` is blank. | Percentage beside `arp4` |

**Report 6** adds government-wide totals. It does not print each agency's `arp1`–`arp6` answers. It sums them:

| Key | Question | Use |
|-----|----------|-----|
| arp1 | Overpayments identified through recovery activities other than recovery audits. | Added to `arp3` for the government-wide amount identified for recovery |
| arp2 | Overpayments recovered through recovery activities other than recovery audits. | Added to `arp6` for the government-wide amount recovered |
| arp3 | Overpayments identified through recovery audits. | Added to `arp1` |
| com1 | Agency compliance status. | Listed under the government-wide report's compliance section |

**Report 9** uses `dpa1`, `dpa2`, `dpa3`, and `dpa5` as described on the agency page. `dpa1`–`dpa3` are also converted to government-wide percentages (yes/no, and how often incorrect information was identified).

### Agency keys that are loaded and not displayed

These keys are in `agency_data_raw` and are not read by a page query:

| Key | Question |
|-----|----------|
| ara1 | Did the agency conduct any recovery activities other than recovery audits? |
| ara2_3_1 | Has the agency determined that recovery audits are not cost-effective for any program? |
| arp16 | Overpayments identified through recovery audits in prior periods that remain outstanding. |
| arp16_5 | Overpayments identified in a prior recovery audit that were determined not collectable this period. |

### Program pages and the agencies-and-programs table

`cyp19` is the high-priority flag. An answer of `yes` marks the program high priority, includes it in congressional report 2, and can give it a program page.

The estimate block on a program page is computed from `all_programs_data_aggregation`. The survey amounts below are what congressional reports and the government-wide statistics use, and what several program-page cause tables read when they are also present in `principal_table_columns`.

| Key | Question | Use |
|-----|----------|-----|
| cyp1 | Dollar amount of outlays. | Annual outlays on congressional reports 3 and 4. Denominator and reduction-target base on the government-wide report. From FY2025 the reduction target is `cyp1` times `cyp20_1` |
| cyp16 | Estimated outlays for the following year. | Through FY2024, the government-wide reduction target multiplies this amount by `cyp20_1`. From FY2025 the statistic no longer uses it |
| cyp20_1 | Following-year improper and unknown payment reduction target, entered as the number that should be displayed as a percent. | Reduction target on congressional report 4. Used in both government-wide target formulas |
| cyp27 | Improper payment dollar amount. | Congressional reports 3 and 4, and the government-wide improper payment total |
| cyp28 | Improper payment rate. | Congressional reports 3 and 4 |
| cyp7 | Unknown payment dollar amount. | Program unknown-payment section, congressional reports 3 and 4, and the government-wide unknown total |
| cyp24 | Unknown payment rate. | Congressional reports 3 and 4 |
| cyp30 | Combined improper and unknown payment dollar amount. | Congressional reports 3 and 4 |
| cyp29 | Combined improper and unknown payment rate. | Congressional reports 3 and 4 |
| cyp21 | Overpayment dollar amount. | Congressional reports 3 and 4 |
| cyp22 | Overpayment rate. | Congressional reports 3 and 4 |
| cyp2 | Overpayments within the agency's control. | Program page amount and congressional report 3 |
| cyp3 | Overpayments outside the agency's control. | Program page amount and congressional report 3 |
| cyp26 | Non-monetary loss dollar amount. | Congressional report 3, and the program page unknown-payment section |
| cyp5 | Underpayment dollar amount. | Program page and congressional reports 3 and 4 |
| cyp23 | Underpayment rate. | Congressional reports 3 and 4 |
| cyp6 | Technically improper payment dollar amount. | Program page and congressional reports 3 and 4 |
| cyp25 | Technically improper payment rate. | Congressional reports 3 and 4 |
| cyp2_1 | Why the overpayments are within the agency's control. | Program overpayment section. In the extract for FY2022–FY2024 |
| cyp4_1 | Why the overpayments are outside the agency's control. | Program overpayment section and congressional report 4 for FY2023–FY2024 |
| cyp6_1 | Causes of technically improper payments. | Program page and congressional report 4 for FY2022–FY2024 |
| cyp8 | Why the payments are unknown. | Program unknown-payment section. Read from `principal_table_columns` |
| rac3 | Why a Phase 2 program is not reporting an improper and unknown payment estimate, and the year an estimate is expected. | Program page ("why no estimate") and congressional reports 3 and 4 |
| cyp30_1 | Causes of the improper and unknown payments. | Program page causes narrative and congressional report 4 from FY2025 |

Cause amounts on the program page and on congressional report 4:

| Key | What it measures | Years on the report |
|-----|------------------|---------------------|
| cyp2_cop1, cyp2_cop2, cyp2_cop3 | Overpayments within agency control because data does not exist, could not be accessed, or was not accessed | Report 4 for FY2023–FY2024. Also used as program-page cause amounts when present |
| cyp3_cop4, cyp3_cop5, cyp3_cop6 | The same three causes for overpayments outside agency control | Report 4 for FY2023–FY2024 |
| cyp21_cop7, cyp21_cop8, cyp21_cop9 | The same three causes for overpayments | Program page and report 4 from FY2025 |
| cyp5_cup1, cyp5_cup2, cyp5_cup3 | The same three causes for underpayments | Program page and report 4 |
| cyp7_ucp1 | Unknown payments from missing vendor or provider documentation | Program page and report 4 for FY2023–FY2024 |
| cyp7_ucp1_1 | Which vendor or provider documentation was missing | Same |
| cyp7_ucp2 | Unknown payments from missing applicant eligibility documentation | Same |
| cyp7_ucp2_1 | Description of that missing eligibility documentation | Same |
| cyp7_ucp3 | Unknown payments from missing state documentation | Same |
| cyp7_ucp3_1 | Description of that missing state documentation | Same |
| cyp7_ucp4 | Unknown payments from missing documentation in a scenario not otherwise listed | Same. `cyp7_ucp4_1` is also the "unknown documentation" explanation on the program page |
| cyp7_ucp4_1 | Description of that scenario | Same |

Mitigation types selected for a payment category. On the program page these are the "actions taken" and "actions planned" lists. On congressional report 2 for FY2023–FY2026, and report 4 where the key is in that year's view, they are the corrective-action type lists. Bracketed codes are stripped before display.

| Key | Question |
|-----|----------|
| cyp2_atp1_8 | Corrective actions taken for overpayments within agency control. FY2023–FY2024 |
| cyp2_app1_8 | Corrective actions planned for overpayments within agency control. FY2023–FY2024 |
| cyp21_atp1_8 | Corrective actions taken for overpayments. FY2025–FY2026 |
| cyp21_app1_8 | Corrective actions planned for overpayments. FY2025–FY2026, and report 2 in both year groups |
| cyp5_atp1_8 | Corrective actions taken for underpayments |
| cyp5_app1_8 | Corrective actions planned for underpayments |
| cyp6_atp1_8 | Corrective actions taken for technically improper payments |
| cyp6_app1_8 | Corrective actions planned for technically improper payments |
| cyp7_atp1_8 | Corrective actions taken for unknown payments |
| cyp7_app1_8 | Corrective actions planned for unknown payments |

Corrective-action narratives on the program page, and on report 2:

| Key | Question | Use |
|-----|----------|-----|
| app1_1 | Automation actions planned | Program actions table through FY2024, and report 2 for FY2023–FY2024 |
| app2_1 | Behavioral or psychological-influence actions planned | Same |
| app3_1 | Training actions planned | Same. A Phase 2 row for this key also flags the program as Phase 2 |
| app4_1 | Change-process actions planned | Same |
| app5_1 | Cross-enterprise sharing actions planned | Same |
| app6_1 | Audit actions planned | Same |
| app7_1 | Predictive-analytics actions planned | Same |
| app8_1 | Statutory-change actions planned | Same |
| atp1_1 | Automation actions taken | Program actions table through FY2024. Counted in the government-wide share of programs reporting an automation action |
| atp2_1 | Behavioral or psychological-influence actions taken | Same pattern for behavioral actions |
| atp3_1 | Training actions taken | Same pattern for training |
| atp4_1 | Change-process actions taken | Same pattern for process change |
| atp5_1 | Cross-enterprise sharing actions taken | Same pattern for sharing |
| atp6_1 | Audit actions taken | Same pattern for audit |
| atp7_1 | Predictive-analytics actions taken | Same pattern for analytics |
| atp8_1 | Statutory-change actions taken | Same pattern for statutory change |
| app9 through app16 | Completion date for the matching planned action. `app9` pairs with `app1_1`, and `app10` through `app16` pair with `app2_1` through `app8_1` | Shown as the completion date on the actions table through FY2024 |
| atp9 through atp16 | Completion date for the matching action taken. `atp9` pairs with `atp1_1`, and `atp10` through `atp16` pair with `atp2_1` through `atp8_1` | Shown as the completion date on the actions table through FY2024 |
| atpapp30_1 | Actions planned or taken, including timelines and completion dates | Program corrective-actions section, report 2 from FY2025, and the actions-taken supplemental text |

`app17_1` and `atp17_1` are excluded from the actions table.

Other program-page narratives:

| Key | Question | Section |
|-----|----------|---------|
| rnp3 | How planned or completed actions address the causes and are proportional to the amount and rate | Corrective actions, including the supplemental block on the actions table |
| rnp4 | Steps to hold managers, programs, and where appropriate states and local governments accountable for targets, prevention, and recovery | Additional information. Also the accountability supplemental text. Present from FY2024 |
| act17_1 | Association of corrective actions with the root cause. Read from `principal_table_columns` | Corrective actions |
| act17_2 | Adequacy of corrective actions. Read from `principal_table_columns` | Corrective actions |
| act17_3 | Implementation of corrective actions. Read from `principal_table_columns` | Corrective actions |
| act17_4 | Combined prioritization, focus, adequacy, and results. Read from `principal_table_columns` | Corrective actions |
| pro1 | Optional additional program-level payment integrity information. Read from `principal_table_columns` | Additional information. In FY2022 a blank `pro1` together with missing outlays drops that program year from the site |
| cyp15 | Whether the program has a baseline for its future outlook. Read from `principal_table_columns` | Future outlook |
| cyp20_2 | Whether the reduction target differs from the estimate, and the explanation. Read from `principal_table_columns` | Future outlook |
| rtp1 | Whether the rate is the lowest improper and unknown rate. Read from `principal_table_columns` | Future outlook |
| rtp4_1 | Why the rate is tolerable. Read from `principal_table_columns` | Future outlook |
| rtp4_2 | Why a tolerable rate has not been determined. Read from `principal_table_columns` | Future outlook |
| rtp4_3 | Why the rate is not tolerable. Read from `principal_table_columns` | Future outlook |
| rap5 | Whether the agency has the internal controls, human capital, and information systems to reduce improper and unknown payments below the point where more spending would cost more than it would save. From FY2025 the question no longer uses the words "tolerable rate"; the definition is unchanged | Future outlook, and the actions-taken supplemental text |
| rap6 | Resources requested in the most recent budget submission to establish and maintain payment integrity | Future outlook, and the actions-taken supplemental text |

### Eligibility keys

For FY2023 and FY2024, agency pages list eligibility themes from `program_data_raw`:

| Keys | Question pattern | Use |
|------|------------------|-----|
| dit1_2 through dit18_2 | Barriers to using that theme's data to prevent improper payments | "Barriers" on the agency eligibility section. The theme name comes from `eligibility_themes` |
| dit1_3 through dit18_3 | The specific eligibility criteria for that theme | "Info" on the same section |

The theme number matches `eligibility_themes.key` (`dit1` is Address/Location, through `dit18` Medical Status).

For FY2025 and FY2026, program pages use:

| Key | Question | Use |
|-----|----------|-----|
| cyp30_dit1_19 | Which data would have helped prevent the improper payments. A multi-select list of themes | Eligibility information on the program page. Bracketed codes are removed during load |
| cyp30_dit19 | Free-text "other" eligibility information | Shown as the Other theme |

Program pages also show an amount for each theme from `principal_table_columns` keys `cyp2_ditN_1` (overpayments within control), `cyp3_ditN_1` (overpayments outside control), and `cyp5_ditN_1` (underpayments), where `N` is the theme number.

### PIIA compliance keys on program records

FY2019–FY2022 agency pages read these keys from `program_data_raw`. An answer of `Non-compliant` fails that criterion.

| Key | Criterion |
|-----|-----------|
| pcp01 | Overall compliance status |
| pcp2 | 1a. Published payment integrity information with the annual financial statement |
| pcp3 | 1b. Posted the annual financial statement and accompanying materials on the agency website |
| pcp4 | 2a. Conducted a risk assessment at least once in the last three years |
| pcp5 | 2b. Adequately concluded whether improper and unknown payments are above the statutory threshold |
| pcp6 | 3. Published improper and unknown payment estimates |
| pcp7 | 4. Published corrective action plans |
| pcp8 | 5a. Published a reduction target |
| pcp9 | 5b. Demonstrated improvement or reached a tolerable rate |
| pcp10 | 5c. Developed a plan to meet the reduction target |
| pcp11 | 6. Reported an improper payment estimate below 10 percent |

These program keys are in the extract and are not displayed: `pcp12` (consecutive years of program noncompliance), `pcp14` (program-level OIG recommendation narrative), and `pcp13_pcp2` through `pcp13_pcp11` (whether the OIG gave concrete recommendations for that criterion). The agency-level keys `pcp12_1` and `pcp14` are displayed, as described above.

`pcp01_1` on `congressional_reports` is the agency's list of non-compliant programs. It is printed on congressional reports 7 and 8. It is a different answer from the program-level `pcp01` compliance status.

### Congressional reports, program keys

Report 3 (Annual Improper Payment Estimation Report) prints `rac3` and the estimate keys `cyp1`, `cyp27`, `cyp28`, `cyp21`, `cyp22`, `cyp2`, `cyp3`, `cyp26`, `cyp5`, `cyp23`, `cyp6`, `cyp25`, `cyp7`, `cyp24`, `cyp30`, and `cyp29`.

Report 4 (Annual Report on Actions to Reduce Improper Payments) prints the estimate and target keys, then the cause amounts. FY2023–FY2024 include `cyp2_1`, `cyp4_1`, `cyp2_cop1`–`cyp2_cop3`, `cyp3_cop4`–`cyp3_cop6`, `cyp6_1`, `cyp8`, and the `cyp7_ucp*` keys. FY2025–FY2026 replace that cause block with `cyp30_1`, `cyp21`, `cyp22`, and `cyp21_cop7`–`cyp21_cop9`, and drop `cyp2`, `cyp3`, `cyp26`, `cyp6_1`, `cyp8`, and the `cyp7_ucp*` keys.

Report 2 prints the mitigation-type keys and, for FY2023–FY2024, `app1_1` through `app8_1`. For FY2025–FY2026 it prints `atpapp30_1` instead of those eight narratives.

## Data Sources

| Source | File | Tables |
|--------|------|--------|
| Payment Integrity data | `MY_OMB_ImproperPayment_Payment_Accuracy_All_Program_vw.csv` | `all_programs_data`, then `all_programs_data_aggregation`, `all_agencies_data_aggregation`, and `government_wide_data_aggregation` |
| Payment Integrity data | `MY_OMB_ImproperPayment_PaymentAccuracy_AgencyData_raw_vw.csv` | `agency_data_raw` |
| Payment Integrity data | `MY_OMB_ImproperPayment_PaymentAccuracy_AgencyData_raw_vw-Congressional.csv` | `congressional_reports` and the agency congressional-report views |
| Payment Integrity data | `MY_OMB_ImproperPayment_PaymentAccuracy_ProgramData_raw_vw.csv` | `program_data_raw` |
| Payment Integrity data | `MY_OMB_ImproperPayment_PaymentAccuracy_ProgramData_raw_vw-Congressional.csv` | `congressional_reports_program` and the program congressional-report views |
| Payment Integrity data | `MY_OMB_ImproperPayment_Payment_Accuracy_Principal_Table_Columns_vw.csv` | `principal_table_columns` |
| Payment Integrity data | `MY_OMB_ImproperPayment_Mitigation_Strategies_vw.csv` | `mitigation_strategies` |
| Payment Integrity data | `MY_OMB_ImproperPayment_Payment_Recovery_Details_unpivotted_vw.csv` | `payment_recovery_details` |
| Payment Integrity data | `MY_OMB_ImproperPayment_Payment_Confirmed_Fraud_vw.csv` | `payment_confirmed_fraud` |
| Payment Integrity data | `MY_OMB_ImproperPayment_Payment_Program_Compliance_vw.csv` | `program_compliance` |
| Payment Integrity data | `MY_OMB_ImproperPayment_Payment_Accuracy_Rate_and_Amt_of_Recovery_vw.csv` | `recovery_amounts` |
| Payment Integrity data | `MY_OMB_ImproperPayment_Payment_IP_Root_Causes_vw.csv` | `ip_root_causes` |
| Payment Integrity data | `KPI_ImproperPaymentSurveyRootCause_vw_IP.csv` | `survey_root_cause` |
| Payment Integrity data | `Risk_Assessment_FULL_FY25.csv` | `fy25_risks` |
| Payment Integrity data | `RiskAssessmentMethodologyChanges.csv` | `risks_methodology_changed` |
| Payment Integrity questionnaires | `website/assets/files/Agency Questionnaire Data Export <year>.xlsx` and `Program Questionnaire Data Export <year>.xlsx` | Question text for survey keys. The site displays answers from the tables above, not from these workbooks |
| Reference files in `data_processing/extracted/` | `Eligibility_Themes.csv`, `Eligibility_Themes_Descriptions.csv`, `ActionsDateMapping.csv`, `IP_Agency_POCs.csv`, `FPIMapping.csv`, `Program_Scorecard_Links.csv` | `eligibility_themes`, `eligibility_themes_descriptions`, `actions_date_mapping`, `ip_agency_pocs`, `program_to_aln`, `program_scorecard_links` |
| SAM.gov | Active assistance-listing search | `active_alns` |

## Notes on Data Processing

### Amounts and rates

- Extract columns whose names include `($M)` are millions of dollars. Aggregated amount columns keep those units without renaming the unit into the column.
- `all_programs_data.IP_Rate` is a ratio. `all_programs_data_aggregation.IP_Rate` multiplies it by 100.
- `Unknown_Payments_Rate` and `Payment_Accuracy_Rate` on the aggregation tables are calculated from amounts. They are percentages.
- `recovery_amounts.Recovery_Rate` stays a ratio of recovered amount to identified amount.

### High-priority and Phase 2 programs

- High priority is survey key `cyp19` equal to `yes`.
- Phase 2 is `principal_table_columns.Reporting_Phases_Current_FY = Phase 2`. The `Phase_2_Program` flag additionally requires the `app3_1` row.
- Program pages are generated for programs in `significant_or_high_priority_programs`.

### Survey text cleanup

- Bracketed codes in mitigation answers and in `cyp30_dit1_19` are removed during transform.
- Congressional report multi-select answers are split on commas. A comma that should stay inside an answer is escaped in the extract and restored before display.
- Key comparisons use `LOWER`, so `CAP5` and `cap5` are the same key.

### Agency names

Display names come from `ip_agency_pocs`. Pages fall back to the acronym when the acronym is not in that table.

## Version Information

**Last updated**: 2026-11-25

**Built from**: `data_processing/transform.py`, `data_processing/load.py`, and `data_processing/load_tools/query.py`

**Primary database file**: `data_processing/transformed/transformed_data.db`
