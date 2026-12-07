# Potentially Hazardous Infrastructure Incidents in City Service Requests

## Executive summary

A conservative text screen of the 2,000 service-request records identified 85 requests (4.25%) whose descriptions explicitly indicate a plausible physical hazard, such as a roadway opening with traffic swerving, exposed electrical danger, a collapse/fall risk, or water forcing pedestrians or vehicles into traffic. These are **hazard-indicated reports, not independently confirmed hazards**. Old Port had the largest concentration by both count and population-adjusted rate (31; 3.69 per 10,000 residents), while Road Maintenance contributed 40 of the 85 screened reports. Urgency assignment is inconsistent with the described risk in 38 of 85 cases marked Routine or Unassigned, and two screened requests remain Open. The patterns are descriptive; no inferential test was performed and no cause is established.

## Scope, labels, and method

- **Tables and grain.** `requests` has 2,000 rows and 2,000 distinct `request_id` values, so analyses below count service-request records. It has 1,986 distinct `incident_id` values (14 more rows than unique IDs); the 85 hazard-indicated requests correspond to 85 distinct incident IDs, so this screen has no repeated hazard-indicated incident IDs. Requests map to districts by `district_id`. `districts` has eight district rows with one population value per district; district rates aggregate requests before joining to that one-row-per-district population table to prevent multiplying requests. No incident ID occurs across districts.
- **Hazard definition.** A request is **hazard-indicated** if its lower-cased free-text description matches the following screen for explicit danger cues: deep roadway openings with swerving; an open street hole; sharp broken concrete; sidewalk collapse and fall risk; a crackling/smoking light pole; a toppled tree with electrical lines or a tree across a lane with swerving; water moving into traffic; a flooded bus stop forcing people into traffic; stormwater pushing people into traffic; a water main flooding an intersection; a ruptured service line flooding an entrance; or a flooded underpass deep enough to cover steps. The precise SQL predicate is reproduced in the quantitative-results queries. This is a reproducible keyword screen, not a validated hazard classifier or an inspection record.
- **Confirmed versus unknown.** The database has no field confirming an on-site hazard assessment. Therefore **none of the 85 is claimed to be confirmed**. The remaining 1,915 requests simply did not match this screen; they are not confirmed safe or negative. They may include hazards expressed with other wording, vague reports, or uncertainty. The `Unassigned` priority label is also distinct from hazard uncertainty: it describes urgency assignment, not whether a hazard exists.
- **Available labels.** Intake categories are Road Maintenance, Sanitation, General Inquiry, Drainage, Streetlight, Water Service, Other, Tree Maintenance, and Traffic Signal. Priorities are High, Routine, and Unassigned. Statuses are Closed and Open; closure reasons include Resolved and Duplicate, with six missing closure reasons (the six Open records). Request creation dates span 2025-01-01 through 2025-12-31; every request has a creation timestamp. The district table provides populations from 61,000 to 95,000 residents. The sum across the eight district populations is 636,000.
- **Time scope.** Monthly comparisons use `created_at` in calendar 2025. `events` is a separate table of district/date-bounded context records (e.g., Rainstorm, Construction, Community Event, Transit Disruption, Cold Snap, and Heatwave); it has no request/incident key and is not used to attribute requests to events or infer causes.

## Quantitative results

### 1. Overall screened volume

**85 of 2,000 requests (4.25%)** matched the hazard-indicated screen. The numerator is request records, the denominator is all request records, and the screen is a report-text signal rather than a confirmation.

```sql
WITH classified AS (
  SELECT *, regexp_matches(lower(description),
    'deep opening.*swerv|open hole in the street|sharp concrete|sidewalk has collapsed.*fall|light pole is crackling.*smoke|tree toppled.*electrical lines|tree is across the lane.*swerv|tree across the lane.*swerv|electrical lines are caught|water is shooting across the road into moving traffic|flooded bus stop.*stepping into moving traffic|flowing across.*pushing people into traffic|water.*moving traffic|pipe burst.*moving traffic|water main.*flood the intersection|service line ruptured.*entrance is flooding|flooded underpass.*deep enough') AS hazard_indicated
  FROM requests
)
SELECT COUNT(*) AS total_requests,
       COUNT(*) FILTER (WHERE hazard_indicated) AS hazard_indicated_requests,
       ROUND(100.0 * COUNT(*) FILTER (WHERE hazard_indicated) / COUNT(*), 2) AS pct_hazard_indicated
FROM classified;
```

### 2. District concentration, both counts and population rates

Old Port had **31 screened requests** among 250 requests and a population-adjusted rate of **3.69 per 10,000 residents** (population 84,000). Riverside had **3** among 227 requests and **0.38 per 10,000 residents** (population 79,000). Across all districts, the 85 screened requests correspond to **1.34 per 10,000 residents** (85 / 636,000 residents). Rates are request counts divided by district population, multiplied by 10,000; they are not exposure-adjusted rates. District count sum is 85.

```sql
WITH hazard_by_district AS (
  SELECT district_id,
         COUNT(*) FILTER (WHERE regexp_matches(lower(description),
           'deep opening.*swerv|open hole in the street|sharp concrete|sidewalk has collapsed.*fall|light pole is crackling.*smoke|tree toppled.*electrical lines|tree is across the lane.*swerv|tree across the lane.*swerv|electrical lines are caught|water is shooting across the road into moving traffic|flooded bus stop.*stepping into moving traffic|flowing across.*pushing people into traffic|water.*moving traffic|pipe burst.*moving traffic|water main.*flood the intersection|service line ruptured.*entrance is flooding|flooded underpass.*deep enough')) AS hazard_count,
         COUNT(*) AS all_requests
  FROM requests
  GROUP BY district_id
)
SELECT d.district_id, d.district_name, d.population,
       h.hazard_count, h.all_requests,
       ROUND(10000.0 * h.hazard_count / d.population, 2) AS hazard_requests_per_10000_residents
FROM hazard_by_district h
JOIN districts d ON h.district_id = d.district_id
ORDER BY hazard_requests_per_10000_residents DESC;
```

### 3. Intake type concentration

Road Maintenance had **40 hazard-indicated requests**, which is **47.06% of the 85 screened requests** (40 of 632 Road Maintenance requests in total). Drainage was next by screened count with 11. This highlights the value of screening descriptions across categories rather than relying on intake labels alone; Road Maintenance is not itself a hazard classification.

```sql
WITH classified AS (
  SELECT *, regexp_matches(lower(description),
    'deep opening.*swerv|open hole in the street|sharp concrete|sidewalk has collapsed.*fall|light pole is crackling.*smoke|tree toppled.*electrical lines|tree is across the lane.*swerv|tree across the lane.*swerv|electrical lines are caught|water is shooting across the road into moving traffic|flooded bus stop.*stepping into moving traffic|flowing across.*pushing people into traffic|water.*moving traffic|pipe burst.*moving traffic|water main.*flood the intersection|service line ruptured.*entrance is flooding|flooded underpass.*deep enough') AS hazard_indicated
  FROM requests
)
SELECT intake_category,
       COUNT(*) FILTER (WHERE hazard_indicated) AS hazard_count,
       COUNT(*) AS request_count,
       ROUND(100.0 * COUNT(*) FILTER (WHERE hazard_indicated) /
         (SELECT COUNT(*) FROM classified WHERE hazard_indicated), 2) AS pct_of_hazard_requests
FROM classified
GROUP BY intake_category
ORDER BY hazard_count DESC, intake_category;
```

### 4. Urgency and incomplete requests

Of 85 hazard-indicated requests, **47 were High, 33 Routine, and 5 Unassigned**. Thus **38/85 (44.71%)** were not labeled High (Routine plus Unassigned). This is a potential urgency-classification inconsistency for review, not proof that every request was misclassified: descriptions may lack context and the screen is not a validated severity assessment. **Two of 85 (2.35%)** were still Open, versus 6 of all 2,000 requests (0.30%). The other 83 screened requests were Closed and had closure timestamps.

```sql
WITH classified AS (
  SELECT *, regexp_matches(lower(description),
    'deep opening.*swerv|open hole in the street|sharp concrete|sidewalk has collapsed.*fall|light pole is crackling.*smoke|tree toppled.*electrical lines|tree is across the lane.*swerv|tree across the lane.*swerv|electrical lines are caught|water is shooting across the road into moving traffic|flooded bus stop.*stepping into moving traffic|flowing across.*pushing people into traffic|water.*moving traffic|pipe burst.*moving traffic|water main.*flood the intersection|service line ruptured.*entrance is flooding|flooded underpass.*deep enough') AS hazard_indicated
  FROM requests
)
SELECT COUNT(*) FILTER (WHERE hazard_indicated) AS hazard_requests,
       COUNT(*) FILTER (WHERE hazard_indicated AND intake_priority = 'High') AS high_priority,
       COUNT(*) FILTER (WHERE hazard_indicated AND intake_priority = 'Routine') AS routine_priority,
       COUNT(*) FILTER (WHERE hazard_indicated AND intake_priority = 'Unassigned') AS unassigned_priority,
       COUNT(*) FILTER (WHERE hazard_indicated AND intake_priority IN ('Routine', 'Unassigned')) AS non_high_priority,
       ROUND(100.0 * COUNT(*) FILTER (WHERE hazard_indicated AND intake_priority IN ('Routine', 'Unassigned')) /
         COUNT(*) FILTER (WHERE hazard_indicated), 2) AS pct_non_high,
       COUNT(*) FILTER (WHERE hazard_indicated AND status = 'Open') AS open_hazard_requests,
       ROUND(100.0 * COUNT(*) FILTER (WHERE hazard_indicated AND status = 'Open') /
         COUNT(*) FILTER (WHERE hazard_indicated), 2) AS pct_hazard_open
FROM classified;
```

### 5. Monthly pattern and elapsed time to closure

December had the largest screened count, **12 of 167 requests (7.19%)**; January had the smallest, 2 of 136 (1.47%). Counts by month are displayed in chart 3. Among records currently marked Closed with a closure timestamp, the median elapsed time from creation to closure was **77.42 hours for 83 hazard-indicated requests** versus **17.61 hours for 1,911 other requests**. This is a descriptive closure interval, not a first-response time, and no statistical significance test was performed.

```sql
WITH classified AS (
  SELECT *, regexp_matches(lower(description),
    'deep opening.*swerv|open hole in the street|sharp concrete|sidewalk has collapsed.*fall|light pole is crackling.*smoke|tree toppled.*electrical lines|tree is across the lane.*swerv|tree across the lane.*swerv|electrical lines are caught|water is shooting across the road into moving traffic|flooded bus stop.*stepping into moving traffic|flowing across.*pushing people into traffic|water.*moving traffic|pipe burst.*moving traffic|water main.*flood the intersection|service line ruptured.*entrance is flooding|flooded underpass.*deep enough') AS hazard_indicated
  FROM requests
), closed_durations AS (
  SELECT hazard_indicated,
         date_diff('second', created_at, closed_at) / 3600.0 AS close_hours
  FROM classified
  WHERE status = 'Closed' AND closed_at IS NOT NULL
)
SELECT hazard_indicated,
       COUNT(*) AS closed_requests,
       ROUND(median(close_hours), 2) AS median_hours_to_closure
FROM closed_durations
GROUP BY hazard_indicated;
```

## Visualizations

1. ![Hazard-indicated requests by district rate](charts/hazard_requests_by_district_rate.png) District rates per 10,000 residents, sorted highest to lowest. The population denominator makes clear that Old Port's higher count is not simply a result of having the largest district population.
2. ![Hazard-indicated requests by intake category](charts/hazard_requests_by_type.png) Screened request counts by intake category, descending. It shows Road Maintenance as the largest count, while screened cues also occur in Drainage, Streetlight, Tree Maintenance, Water Service, Other, and General Inquiry.
3. ![Hazard-indicated requests by month](charts/hazard_requests_by_month.png) Monthly counts of screened requests by creation month in 2025. This is a descriptive time pattern, not evidence of a seasonal cause.

## Caveats

- **Uncertain labels and text-screen error:** Free-text reports are resident descriptions, not inspections. The keyword predicate can miss a hazard described with different words and can match text that needs context or contains negation. A nonmatch is not proof of no hazard; the 85 are not confirmed incidents. `Unassigned` is an urgency label, not a finding of unknown hazard status.
- **Population differences:** District populations differ (61,000–95,000), so raw counts alone can mislead. Per-capita rates account for population size but not differences in infrastructure inventory, road miles, reporting propensity, traffic exposure, or service access; they should not be read as comparative physical risk without further adjustment.
- **Request versus incident grain:** Request IDs are unique, but 14 request rows are beyond the count of unique incident IDs. Counts here are service-request records. The hazard-indicated subset happens to contain 85 distinct incident IDs. District population was joined only after grouping requests by district, avoiding duplicated population weights.
- **Incomplete work/status:** Current status is only a snapshot: six requests are Open overall, including two hazard-indicated ones. A Closed label does not establish that the underlying hazard was remedied; some closed requests have a Duplicate reason. No status history or independent verification is available.
- **Response/closure time:** `created_at` and `closed_at` allow a creation-to-closure interval for closed requests, but there is no first-assignment or first-response timestamp. That interval is not a response-time measure, and current Open requests have no closure interval yet. Closed rows can also include duplicate records, and comparing group medians does not establish that hazard type caused a slower close.
- **Time/event attribution and inference:** Requests span 2025 and monthly differences may reflect reporting volume or operational/data patterns. The separate `events` table has no request-level link. No hypothesis test, uncertainty interval, or causal analysis was run; none of these descriptive clusters is called statistically significant.

## Recommendation

Audit the **31 hazard-indicated Old Port requests** against dispatch/inspection records and the underlying locations, and specifically review the 38 hazard-indicated requests marked Routine or Unassigned (33 Routine, 5 Unassigned) for triage consistency. Start with Old Port's high rate and roadway/traffic-risk descriptions, but validate each report before changing policy. This is a targeted investigation prompted by descriptive concentration, not evidence that district location or priority labels caused hazards or delays.
