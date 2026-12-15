# OEE Production Dashboard (Grafana)

Live OEE and production monitoring for the machines VF1, VF2, VF3 and EXTRUDER,
with machine pages, operator call buttons, setup forms, a report page and a
daily report by e-mail. Built with Grafana and SQL.

## Problem
In many factories low OEE, machine stoppages and missed targets are found only
at the end of the shift. Stop reasons are not recorded, operator and model
changes are written on paper, and managers must ask each machine for numbers.

## Solution
One dashboard that shows OEE, production against target, downtime reasons and
alerts for every machine in real time. Operators press call buttons to record
why a machine stopped. Supervisors set operator, model, cycle time and shift
timing from simple forms. A report page and a daily PDF + CSV report by e-mail
give the management the full picture without opening the dashboard.

## Tech Stack
Grafana | SQL | HTML/CSS (custom panels)

## How OEE is calculated
```
OEE = Availability x Performance x Quality
```
- **Availability** = run time / planned production time
- **Performance** = (cycle time x parts made) / run time
- **Quality** = good parts / total parts
- **Target per hour** = 3600 / cycle time (example: 15 s cycle = 240 parts per hour, 1,920 in an 8 h shift)

## Page 1: Overview
![Overview](OVERVIEW.png)

- OEE gauge for every machine (VF1, VF2, VF3, EXTRUDER) with Availability, Performance and Quality
- Machine status chip (Running, No Load, No Electricity ...)
- Production and Quality panel: total production, target, achievement, good, reject, quality
- Shift wise OEE for today (Morning / Night)
- Real time status table with OEE, status, run time and down time
- Loss analysis (downtime) donut by reason
- Key alerts list (No Load, low OEE, reject %, downtime)
- Machine cards with production / target, reject, item code, operator and the 5 call buttons
  (Load, Manpower, Electricity, Tool, Setting) with presses and minutes
- Menu: Overview, VF1, VF2, VF3, EXTRUDER, Live Asset, Asset Performance, Machine Summary, Downtime, Scheduler, Report

## Page 2: Machine Page
![Machine page](MACHINE_PAGE.png)

- Machine OEE gauge with Availability, Performance and Quality
- Production: model target, model production, achievement, balance, shift production / target, reject count and %
- Machine info: item code, operator, cycle time, run time, down time
- Model wise production
- Status timeline of the shift (Running, Idle, No Tool, No Load, Under Setting, No data) and % run
- Hourly OEE trend and hourly production
- Call button pressed table (presses and downtime minutes)
- Downtime by reason, shift wise OEE and shift wise production
- Recent downtime events and alerts

## Page 3: Machine Setup (form)
![Machine setup](MACHINE_SETUP.png)

- One card per machine: operator name, model / item, shift and cycle time (seconds)
- "Effective from" date and time (IST) with **Now** and **Shift start** buttons
- Past time corrects the data, future time schedules the setup
- Target per hour and full-shift target are calculated automatically from the cycle time
- Last change shown at the bottom of every card
- **Reload from DB** and **Save setup** buttons

## Page 4: Shift Timing Setup
![Shift setup](SHIFT_SETUP.png)

- Up to 3 shifts (Morning, Evening, Night) with name, "Use this shift", start and end time
- Duration of each shift is shown
- 24-hour preview bar with a check that all 24 hours are covered and nothing overlaps
- **Reload from DB** and **Save shift timing** buttons

## Page 5: Report
The report page gives a complete OEE report for any dates selected by the user
(a day runs from 08:00 to 08:00).

![Report page 1](REPORT_PAGE_1.png)
![Report page 2](REPORT_PAGE_2.png)

- Filters: from / to date and time (IST), shift, machine
- KPI cards: Plant OEE, Availability, Performance, Quality, Production vs target, Rejects
- Machine OEE summary: OEE, A / P / Q, production, target, achievement, reject, run time, down time
- Shift wise OEE (Morning vs Night) and hourly OEE trend with the 85% world-class line
- Loss analysis: Performance, No Load, No Manpower, No Electricity, No Tool, Under Setting
- Downtime by machine and reason
- Call button summary (presses and minutes per machine)
- Top downtime events and written observations
- Download as PDF, Summary CSV, Data CSV or HTML
- Colours: green 85% and above, amber 60 to 85%, red below 60%

## Daily Report E-mail
![Daily report e-mail](DAILY_REPORT_EMAIL.png)

Every morning the report of the previous production day is e-mailed with two attachments:

- **PDF report** (2 pages)
- **CSV file** with all hourly readings of every machine

The e-mail shows the overall status, plant OEE, production, target achieved, stoppage time,
a machine summary table and key observations.

The PDF contains:
- Overall status and key figures
- Machine OEE summary and shift wise performance
- Hourly OEE trend
- Loss analysis and downtime by machine
- Call button summary and top downtime events
- Observations and signature lines (prepared, verified, approved)

## Sample Report
[Download sample daily report (PDF)](SAMPLE_DAILY_REPORT.pdf)

[Download sample hourly data (CSV)](SAMPLE_HOURLY_DATA.csv)

HTML design files of the report page, PDF and e-mail are in the folder [report-design](report-design).

## Note
Client details are removed and all data shown is demo data.

## Author
Nikhil Chauhan
Email: nikhilch2810@gmail.com
