# Major Incident Management Dashboard (Tableau)
## Objective
An interactive Tableau dashboard analysing incident volume, resolution time, root causes, post-incident follow-up and service risk. All data is synthetic.

**Live dashboard:** [View on Tableau Public](https://public.tableau.com/app/profile/swathy.chandran/viz/MIMDashboard/MIMDashboard?publish=yes&showOnboarding=true)

## Dashboard Contents
KPI tiles: Total incidents, P1 + P2, median MTTR and SLA met
Monthly volume by priority: stacked area chart
RCA status by priority: 100% stacked bar chart
Root cause Pareto: incident counts with cumulative percentage
MTTR spread by priority: box plot on a log scale
Service risk: incidents vs average MTTR (size = P1 + P2, colour = SLA breach %)

## Key insights
-Volume: incidents peaked in December, at about 140.
-Root cause: five causes drive about 81% of incidents, led by Change Failure.
-Resolution: higher-priority incidents were resolved faster, with a median MTTR of 18.57 hours overall.
-SLA: 73% met, so 27% were missed.
-RCA: only about 54% of P1 RCAs are completed.
-Service risk: Mobile App has high volume and a high SLA breach rate.

## Tools
Tableau, CSV
