# SignalDesk Workflow Health Check

## Track A: Fictional Domain Packet

### What I Built
I built a Jupyter Notebook — [**notebook.ipynb**](notebook.ipynb), that analyzes the health of SignalDesk AI workflows.

### Who It Is For

This artifact is for **SignalDesk teammates**, primarily the *Sales*, *Support*, and *Product* teams.

### Data Or Source Used

I used the provided dataset [**sample-data/product_usage_events.csv**](sample-data/product_usage_events.csv) and the fictional domain context in [**sample-data/domain-packet.md**](sample-data/domain-packet.md).

### Assumptions I Made

I used a cumulative **5-point system** to identify what may work well, where the statuses are:

- "Good" for 4 and 5 points
- "Average" for 2 and 3 points
- "Poor" for less than 2 points

These statuses and scores are used as signals of effectiveness or possible problems.

I also used:

- **logical checks** for the lead funnel
- **IQR** to find outliers
- **z-score** to find unusual data

to identify suspicious data.

### Data Issues Or Caveats I Noticed

- Lead summary source email has two **unusual** records on August 5, 2026. One record is marked as a **duplicate**, and another has the note "traffic spike from demo account". These records may affect the interpretation of workflow performance for this date.

- Reply draft source queue has one **unusual** record that is also an **outlier** on August 7, 2026. The note "review policy changed mid-day" makes the review-related metrics difficult to compare directly with other records.

- Feedback clustering source manual has one **unusual** record on August 2, 2026. Because the source is manual, this record may require additional investigation before interpreting it as a workflow performance issue.

### What I Would Do Next With More Time

- I would **investigate the demo-account** traffic spike and validate incoming lead activity for the email source.

- I would also analyze the impact of the **review policy change** on Reply draft performance.

- I would **investigate** whether the **manual** Feedback clustering workflow has usability or performance issues.
