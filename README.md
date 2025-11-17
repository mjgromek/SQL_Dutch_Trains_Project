# Introduction
This project explores the performance of Dutch (and surrounding) train services using SQL.  
By querying several months of timetable and delay data, it identifies where the network runs smoothly and where things tend to break down.

Specifically, the analysis focuses on:

- **Punctuality by station** – which stations are most and least reliable?
- **Delay patterns over time** – by hour of day and weekday vs weekend.
- **Reliability by train number** – which trains are consistently problematic?
- **Delay propagation** – how delays grow or recover along a trip and along specific route segments.
- **Delay origins vs recovery** – at which stations delays typically start vs get fixed.
- **Worst days on the network** – which dates show the highest overall disruption.

The goal is to turn raw operations data into **clear, data-driven insights** about where and when delays happen, and how they spread through the network.

SQL scripts live in:

- `01_warmup_exploration/`
- `02_project_analysis/`
- `sql_load/`

---

# Background

Train punctuality is critical in the Netherlands, where a dense and frequent rail network moves huge numbers of people every day. Small delays can quickly cascade, affecting multiple trains, stations, and even days.

To better understand how the network behaves, I loaded several months of service data (Oct 2024 – Mar 2025) into PostgreSQL. Each row represents a **stop** of a **service**, with information on:

- Service date, company, train number, and service type.
- Station code/name, arrival and departure times.
- Arrival and departure delays (in minutes).
- Flags for completely or partly cancelled services, and cancelled stops.
- Platform information and platform changes.

Before the main project analysis, I used warm-up queries to:

- Get an **overview** of the dataset and time coverage.
- Explore **operators and service types** (NS, NS International, Eurostar, Nightjet, replacement buses, etc.).
- Find the **busiest stations** by number of stops.
- Measure **daily service volume** across the period.
- Compute basic **average delays per station**.
- Summarize **cancellations** by date and operator.

These warm-ups live in `01_warmup_exploration` and helped shape the more focused questions below.

### The questions I wanted to answer through my SQL queries were

1. Which stations have the **best and worst on-time departure performance**?
2. How does **average delay vary by time of day**?
3. Are **weekdays** more delayed than **weekends**?
4. Which **train numbers** are the least reliable (delays + cancellations)?
5. How does delay **propagate along a trip** for different service types?
6. At which stations do delays **start** vs **get recovered**?
7. Which **route segments** (station → next station) are most prone to delay growth?
8. Which **days** are the most disrupted overall?

---

# Tools I Used

For this deep dive into Dutch train performance, I used:

- **SQL (PostgreSQL)** – The core of the project, used for all analysis (CTEs, window functions, conditional aggregation).
- **pgAdmin 4** – To connect to PostgreSQL, run queries, and inspect results.
- **Visual Studio Code** – Main workspace for organizing `.sql` files and iterating on analysis.
- **CSV data files** – Monthly service snapshots (`services-2024-10.csv` … `services-2025-03.csv`) loaded via custom SQL in `sql_load`.

---

# The Analysis

Each query in `02_project_analysis` digs into a different angle of punctuality and reliability. Together, they build a narrative about **where delays come from, how they spread, and when the network struggles most**.

---

### 1. On-Time Performance by Station

**File:** `02_project_analysis/1_on_time_performance_by_station.sql`  

To see which stations run the tightest operation, I calculated the **share of departures that leave exactly on time** (delay = 0) at each station, considering only stations with at least 50 departures.

```sql
SELECT 
    stop_station_name,
    COUNT(*) FILTER (WHERE stop_departure_delay = 0) AS on_time_departures,
    COUNT(stop_departure_delay) AS total_departures_with_delay,
    ROUND(
        100.0 * COUNT(*) FILTER (WHERE stop_departure_delay = 0)
        / NULLIF(COUNT(stop_departure_delay), 0),
        2
    ) AS percentage_on_time
FROM train_services
WHERE stop_departure_delay IS NOT NULL
GROUP BY stop_station_name
HAVING COUNT(stop_station_name) > 50
ORDER BY percentage_on_time DESC
LIMIT 10;
```

I also run the same query ordered ascending to find the worst on-time stations.

Key Insights:

- Several smaller or regional stations show 100% on-time departures (with the >50 departure filter), indicating extremely reliable operations there.
- Stations like Wijhe, Leeuwarden Camminghaburen, Nuth, and Hengelo Gezondheidspark sit at the bottom, with only ~20–36% of departures exactly on time — delays are more common than punctual departures.

### 2. Delay by Time of Day

**File**: `02_project_analysis/2_delay_by_time_of_day.sql`

To understand when delays are most likely, I grouped by hour of departure and averaged the departure delay.

```sql
SELECT 
    EXTRACT(HOUR FROM stop_departure_time) AS hour, 
    ROUND(AVG(stop_departure_delay), 2) AS delay
FROM train_services
WHERE stop_departure_time IS NOT NULL
GROUP BY hour
ORDER BY delay DESC;
```

Key Insights:

- The highest average delays occur in the night / early morning (around 01:00–03:00), with peaks near 1.9 minutes.
- Daytime and evening hours mostly sit between 0.7 and 1.1 minutes average delay, showing relatively stable performance.
- Overall variation is modest: the network doesn’t completely break at rush hour, but nights are slightly more delay-prone.

### 3. Delay by Weekday vs Weekend

**File**: `02_project_analysis/3_delay_by_weekday_vs_weekend.sql`

Here I classified each service date as weekday vs weekend and looked at the average maximum delay per service.

```sql
SELECT
  CASE
    WHEN EXTRACT(ISODOW FROM service_date) IN (6, 7) THEN 'weekend'
    ELSE 'weekday'
  END AS day_type,
  ROUND(AVG(service_maximum_delay), 2) AS avg_max_delay,
  COUNT(DISTINCT service_rdt_id) AS num_services
FROM train_services
GROUP BY day_type
ORDER BY day_type;
```

Key Insights:

- Weekdays have a slightly higher average maximum delay (0.24 min) than weekends (0.20 min).
- Service volume is much higher on weekdays (~893k services vs ~311k on weekends), reflecting typical commuter demand.
- Despite that load, the difference in maximum delays is small — but it confirms that the network is a bit more strained during the workweek.


### 4. Best and Worst Trains (by Train Number)

**File**: `02_project_analysis/4_best_and_worst_trains.sql`

To identify particularly problematic services, I aggregated performance per train number, including delays and cancellations.

```sql
SELECT
    service_train_number,
    ROUND(AVG(service_maximum_delay), 2) AS avg_max_delay,
    ROUND(
        100.0 * COUNT(*) FILTER (WHERE service_maximum_delay > 5)
        / COUNT(*),
        2
    ) AS pct_delayed_over_5,
    ROUND(
        100.0 * COUNT(*) FILTER (WHERE service_maximum_delay > 15)
        / COUNT(*),
        2
    ) AS pct_delayed_over_15,
    ROUND(
        100.0 * COUNT(*) FILTER (WHERE service_completely_cancelled = TRUE)
        / COUNT(*),
        2
    ) AS pct_completely_cancelled,
    ROUND(
        100.0 * COUNT(*) FILTER (WHERE service_partly_cancelled = TRUE)
        / COUNT(*),
        2
    ) AS pct_partly_cancelled
FROM train_services
GROUP BY service_train_number
HAVING COUNT(stop_station_name) > 50
ORDER BY avg_max_delay DESC
LIMIT 10;
```

Key Insights:

- Certain trains (e.g. 29602, 29601) show extremely high average maximum delays (up to ~44 minutes) with significant shares of >5 and >15-minute delays.
- Some services, like train 304155, have slightly lower delays but 100% partial cancellations, indicating severe reliability issues in completion.
- Several train numbers combine high delays and elevated cancellation rates, making them high-risk services from a passenger point of view.

### 5. Delay Propagation Along Trip (by Service Type)

**File**: `02_project_analysis/5_delay_propagation_along_trip.sql`

This analysis asks: once a train is delayed, do certain service types tend to recover or accumulate more delay between stops?

I used a window function (LAG) to compare each stop’s arrival delay to the previous stop within the same service, then aggregated by service_type.

```sql
WITH stop_deltas AS (
    SELECT
        service_rdt_id,
        service_type,
        service_company,
        service_date,
        stop_station_code,
        stop_station_name,
        stop_arrival_time,
        stop_arrival_delay,

        LAG(stop_station_code)  OVER (
            PARTITION BY service_rdt_id
            ORDER BY stop_arrival_time
        ) AS prev_station_code,

        LAG(stop_station_name)  OVER (
            PARTITION BY service_rdt_id
            ORDER BY stop_arrival_time
        ) AS prev_station_name,

        LAG(stop_arrival_delay) OVER (
            PARTITION BY service_rdt_id
            ORDER BY stop_arrival_time
        ) AS prev_arrival_delay
    FROM train_services
    WHERE stop_arrival_delay IS NOT NULL
      AND (stop_arrival_cancelled = FALSE OR stop_arrival_cancelled IS NULL)
),

segment_deltas AS (
    SELECT
        service_rdt_id,
        service_type,
        service_company,
        service_date,
        prev_station_code AS from_station_code,
        prev_station_name AS from_station_name,
        stop_station_code AS to_station_code,
        stop_station_name AS to_station_name,
        prev_arrival_delay,
        stop_arrival_delay,
        stop_arrival_delay - prev_arrival_delay AS delta_delay,
        CASE
            WHEN stop_arrival_delay - prev_arrival_delay > 0 THEN 'worse'
            WHEN stop_arrival_delay - prev_arrival_delay < 0 THEN 'recovered'
            ELSE 'same'
        END AS delta_category
    FROM stop_deltas
    WHERE prev_arrival_delay IS NOT NULL
)
SELECT
    service_type,
    COUNT(*) AS num_segments,
    ROUND(AVG(delta_delay), 2) AS avg_delta_delay,
    ROUND(
        100.0 * COUNT(*) FILTER (WHERE delta_delay > 0) / COUNT(*),
        2
    ) AS pct_segments_worse,
    ROUND(
        100.0 * COUNT(*) FILTER (WHERE delta_delay < 0) / COUNT(*),
        2
    ) AS pct_segments_recovered,
    ROUND(
        100.0 * COUNT(*) FILTER (WHERE delta_delay = 0) / COUNT(*),
        2
    ) AS pct_segments_same
FROM segment_deltas
GROUP BY service_type
ORDER BY avg_delta_delay DESC;
```
Key Insights:

- International and night services (e.g. European Sleeper, Nightjet, ICE International, Eurostar) show the highest average delay growth per segment (~0.19–0.30 minutes), though most segments still keep the same delay.
- Core domestic types (Intercity, Sprinter, Stoptrein) have near-zero avg delta_delay and ~93% of segments with unchanged delay – they are relatively stable between stops.
- Replacement modes (bus/metro/taxibus instead of train) show almost 100% “same” segments, meaning delay hardly changes between their recorded stops.

### 6. Where Delays Start vs Recover (by Station)

**File**: `02_project_analysis/6_delay_start_vs_recover.sql`

Here I classify each stop as:

“Delay starts here” – arrival on time (or early), departure late.

“Delay recovered here” – arrival late, departure with a smaller delay.

```sql
WITH valid_stops AS (
    SELECT
        stop_station_code,
        stop_station_name,
        stop_arrival_delay,
        stop_departure_delay,
        stop_arrival_cancelled,
        stop_departure_cancelled,
        stop_departure_time
    FROM train_services
    WHERE stop_arrival_delay IS NOT NULL
      AND stop_departure_delay IS NOT NULL
      AND stop_departure_time  IS NOT NULL
      AND (stop_arrival_cancelled   IS FALSE OR stop_arrival_cancelled IS NULL)
      AND (stop_departure_cancelled IS FALSE OR stop_departure_cancelled IS NULL)
),

classified_stops AS (
    SELECT
        stop_station_code,
        stop_station_name,
        stop_arrival_delay,
        stop_departure_delay,
        CASE WHEN stop_arrival_delay <= 0 THEN 1 ELSE 0 END AS arrival_on_time_flag,
        CASE WHEN stop_arrival_delay >  0 THEN 1 ELSE 0 END AS arrival_late_flag,
        CASE WHEN stop_departure_delay > 0 THEN 1 ELSE 0 END AS departure_late_flag
    FROM valid_stops
),

station_stats AS (
    SELECT
        stop_station_code,
        stop_station_name,
        COUNT(*) AS total_stops,
        SUM(
            CASE
                WHEN arrival_on_time_flag = 1
                 AND departure_late_flag   = 1
                THEN 1 ELSE 0
            END
        ) AS num_delay_starts,
        SUM(
            CASE
                WHEN arrival_late_flag = 1
                 AND stop_departure_delay < stop_arrival_delay
                THEN 1 ELSE 0
            END
        ) AS num_delay_recovers
    FROM classified_stops
    GROUP BY stop_station_code, stop_station_name
    HAVING COUNT(*) >= 100
)

SELECT
    stop_station_code,
    stop_station_name,
    total_stops,
    num_delay_starts,
    ROUND(100.0 * num_delay_starts   / NULLIF(total_stops, 0), 2) AS pct_delay_starts,
    num_delay_recovers,
    ROUND(100.0 * num_delay_recovers / NULLIF(total_stops, 0), 2) AS pct_delay_recovers
FROM station_stats
ORDER BY pct_delay_starts DESC
LIMIT 15;
```

Key Insights:

- Stations like Loppersum (LP) and Appingedam (APG) stand out: at Loppersum, ~41% of stops see a delay start (on-time arrival → late departure), but almost no delay recovery.
- Several regional stations (e.g. Boven-Hardinxveld, Dalfsen, Scheemda, Warffum, Hurdegaryp) show 15–23% of stops as delay starts, meaning they frequently introduce new delays.
- A few stations, such as Roosendaal, show relatively high delay recovery percentages, acting as locations where delays are often absorbed rather than generated.

### 7. Most Problematic Route Segments

**File**: `02_project_analysis/7_problematic_route_segments.sql`

Here I look at delay change per segment (from_station → to_station), aggregated across all services, and keep only segments with at least 50 trips.

```sql
WITH stop_deltas AS (
    SELECT
        service_rdt_id,
        service_type,
        service_company,
        service_date,
        stop_station_code,
        stop_station_name,
        stop_arrival_time,
        stop_arrival_delay,
        stop_arrival_cancelled,
        LAG(stop_station_code)  OVER (
            PARTITION BY service_rdt_id
            ORDER BY stop_arrival_time
        ) AS prev_station_code,
        LAG(stop_station_name)  OVER (
            PARTITION BY service_rdt_id
            ORDER BY stop_arrival_time
        ) AS prev_station_name,
        LAG(stop_arrival_delay) OVER (
            PARTITION BY service_rdt_id
            ORDER BY stop_arrival_time
        ) AS prev_arrival_delay
    FROM train_services
    WHERE stop_arrival_delay IS NOT NULL
      AND (stop_arrival_cancelled IS FALSE OR stop_arrival_cancelled IS NULL)
),

segment_deltas AS (
    SELECT
        service_rdt_id,
        service_type,
        service_company,
        service_date,
        prev_station_code AS from_station_code,
        prev_station_name AS from_station_name,
        stop_station_code AS to_station_code,
        stop_station_name AS to_station_name,
        prev_arrival_delay,
        stop_arrival_delay,
        stop_arrival_delay - prev_arrival_delay AS delta_delay
    FROM stop_deltas
    WHERE prev_station_code IS NOT NULL
      AND prev_arrival_delay IS NOT NULL
),

segment_stats AS (
    SELECT
        from_station_code,
        from_station_name,
        to_station_code,
        to_station_name,
        COUNT(*) AS num_trips_on_segment,
        ROUND(AVG(delta_delay), 2) AS avg_delta_delay,
        ROUND(
            100.0 * COUNT(*) FILTER (WHERE delta_delay > 0) / COUNT(*),
            2
        ) AS pct_delay_increased,
        ROUND(
            100.0 * COUNT(*) FILTER (WHERE delta_delay < 0) / COUNT(*),
            2
        ) AS pct_delay_decreased,
        ROUND(
            100.0 * COUNT(*) FILTER (WHERE delta_delay = 0) / COUNT(*),
            2
        ) AS pct_delay_same
    FROM segment_deltas
    GROUP BY
        from_station_code,
        from_station_name,
        to_station_code,
        to_station_name
    HAVING COUNT(*) >= 50
)

SELECT
    from_station_code,
    from_station_name,
    to_station_code,
    to_station_name,
    num_trips_on_segment,
    avg_delta_delay,
    pct_delay_increased,
    pct_delay_decreased,
    pct_delay_same
FROM segment_stats
ORDER BY avg_delta_delay DESC, num_trips_on_segment DESC
LIMIT 50;
```

Key Insights:

- The worst segments by average delay growth are predominantly international or long-distance legs, such as:
- Münster (Westf) Hbf → Rheine (+28.83 min),
- Bad Bentheim → Deventer (+15.63 min),
- Mannheim Hbf → Frankfurt Flughafen Fernb (+12.09 min),
with over half of trips on these legs getting worse.
- Cross-border and trunk corridors (e.g. Berlin–Hannover–Bünde, Köln–Düsseldorf, Brussel-Zuid–Antwerpen, Bad Bentheim–Hengelo) regularly accumulate +4–12 minutes on average.
- Domestic legs like Rotterdam Centraal → Amsterdam Centraal, Roosendaal → Rotterdam Centraal, and Hengelo → Deventer show moderate but consistent delay growth (~2–5 minutes),
 marking them as key internal bottlenecks
 
 ### 8. Worst Days: Daily Disruption Score

**File**: `02_project_analysis/8_worst_days.sql`

Finally, I built a composite disruption_score per day, combining:

- average arrival delay,
- number of completely cancelled services,
- number of partly cancelled services,
- number of heavily delayed stops (arrival delay ≥ 15 minutes),
with heavier weight on cancellations.

```sql
WITH daily_stats AS (
    SELECT 
        service_date, 
        AVG(stop_arrival_delay) AS avg_arrival_delay,
        COUNT(DISTINCT service_rdt_id) AS num_services_total,
        COUNT(DISTINCT service_rdt_id) FILTER (
            WHERE service_completely_cancelled = TRUE
        ) AS num_services_completely_cancelled,
        COUNT(DISTINCT service_rdt_id) FILTER (
            WHERE service_partly_cancelled = TRUE
        ) AS num_services_partly_cancelled,
        COUNT(*) FILTER (
            WHERE stop_arrival_delay >= 15
        ) AS num_heavily_delayed_stops
    FROM train_services
    WHERE stop_arrival_delay IS NOT NULL
    GROUP BY service_date
)

SELECT
    service_date,
    ROUND(
        avg_arrival_delay
        + 10 * num_services_completely_cancelled
        + 5  * num_services_partly_cancelled
        + 0.1 * num_heavily_delayed_stops,
        2
    ) AS disruption_score,
    avg_arrival_delay,
    num_services_total,
    num_services_completely_cancelled,
    ROUND(
        100.0 * num_services_completely_cancelled / NULLIF(num_services_total, 0),
        2
    ) AS pct_services_completely_cancelled,
    num_services_partly_cancelled,
    ROUND(
        100.0 * num_services_partly_cancelled / NULLIF(num_services_total, 0),
        2
    ) AS pct_services_partly_cancelled,
    num_heavily_delayed_stops
FROM daily_stats
ORDER BY disruption_score DESC
LIMIT 20;
```

Key Insights:

- The most disrupted days cluster around late November 2024 (e.g. 2024-11-27, 2024-11-22, 2024-11-28), with:
- hundreds of complete cancellations, 11–17% of services partly cancelled,
and thousands of heavily delayed stops.
- Some days with moderate average arrival delay (~1 minute) still rank highly because of many cancellations and heavy delays (e.g. 2025-02-21).
- Overall, top disruption days are characterized by 5–8% of services completely cancelled and a large number of stops ≥ 15 minutes late, pointing to systemic issues (weather, strikes, or infrastructure problems) rather than isolated delays.

# What I Learned

Working on this project significantly improved my SQL and analytical skills:

🧩 Complex Query Design
Used CTEs, window functions (LAG), and conditional aggregation (FILTER, CASE) to structure multi-step analyses on delays, cancellations, and segments.

📊 Aggregation & Percentages
Practiced grouping at different levels (station, train number, segment, day) and converting raw counts into interpretable KPIs like on-time percentages and disruption scores.

🚆 Operational Insight
Learned how delays can start at specific stations, propagate along critical segments, and cluster on certain days, giving a realistic picture of network reliability.

🧠 Framing Questions from Data
Turned vague ideas like “Where do delays come from?” into concrete SQL questions and metrics that capture delay starts, recovery, and propagation.

# Closing Thoughts

This project turned a large, messy dataset of train movements into a coherent story about punctuality, reliability, and weak points in the Dutch rail network.

By looking at performance per station, per train, per segment, and per day, it highlights:
- Stations that frequently create delays vs those that absorb them.
- Routes and train numbers that are consistently risky.
- Times and days where the system is most vulnerable.

The same approach could be extended with more data (weather, infrastructure works, events) or used by operators to prioritize interventions. For me, it was a great way to deepen my SQL skills and practice building an end-to-end data story from raw operational logs.