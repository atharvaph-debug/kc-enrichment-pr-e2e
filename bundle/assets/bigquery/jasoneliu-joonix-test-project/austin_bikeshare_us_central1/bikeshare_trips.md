---
type: table-context
title: bikeshare_trips
description: Context overlay for bikeshare_trips.
generated:
  by: dataplex-enrichment-agent/1.0
resource: projects/jasoneliu-joonix-test-project/locations/us-central1/entryGroups/@bigquery/entries/bigquery.googleapis.com/projects/jasoneliu-joonix-test-project/datasets/austin_bikeshare_us_central1/tables/bikeshare_trips
sources:
- id: '1'
  resource: about:sanitized
  title: 'table metadata: jasoneliu-joonix-test-project.austin_bikeshare_us_central1.bikeshare_trips'
links:
  dataplex-types.global.reference:
  - target: jasoneliu-joonix-test-project.austin_bikeshare_us_central1.bikeshare_trips
    id: projects/jasoneliu-joonix-test-project/locations/us-central1/entryGroups/@bigquery/entries/bigquery.googleapis.com/projects/jasoneliu-joonix-test-project/datasets/austin_bikeshare_us_central1/tables/bikeshare_trips
x-kcmd:
  v: 1
  entryId: assets/bigquery/jasoneliu-joonix-test-project/austin_bikeshare_us_central1/bikeshare_trips
  name: assets/bigquery/jasoneliu-joonix-test-project/austin_bikeshare_us_central1/bikeshare_trips
  entryType: projects/dataplex-types/locations/global/entryTypes/document
  parentEntry: projects/jasoneliu-joonix-test-project/locations/us-central1/entryGroups/atharva-github-pr-e2e/entries/assets/bigquery/jasoneliu-joonix-test-project/austin_bikeshare_us_central1
  aspects:
    dataplex-types.global.document:
      job:
        name: enrichment-agent/enrich-ae07c1974cec4e42
        runTime: '2026-12-01T20:02:03Z'
  links:
    dataplex-types.global.reference:
    - target: jasoneliu-joonix-test-project.austin_bikeshare_us_central1.bikeshare_trips
      id: projects/jasoneliu-joonix-test-project/locations/us-central1/entryGroups/@bigquery/entries/bigquery.googleapis.com/projects/jasoneliu-joonix-test-project/datasets/austin_bikeshare_us_central1/tables/bikeshare_trips
---
# bikeshare_trips Overview

The `bikeshare_trips` table contains trip-level records for municipal bike share operations in Austin [1]. Each record captures rider trip activity across docking station infrastructure, tracking journey timing, bicycle identification, subscriber classification, and origin and destination stations.

## Purpose

The `bikeshare_trips` table records individual rider journeys across the Austin municipal bike share system [1]. Spanning 2,145,499 records and 238.2 MiB of storage [1], it serves as the operational dataset for evaluating trip volume, duration, fleet utilization, and origin-to-destination transit patterns between bike share stations.

## Columns & Metrics

- **`trip_id`** (`STRING`)
- **`subscriber_type`** (`STRING`)
- **`bike_id`** (`STRING`)
- **`bike_type`** (`STRING`)
- **`start_time`** (`TIMESTAMP`)
- **`start_station_id`** (`INTEGER`)
- **`start_station_name`** (`STRING`)
- **`end_station_id`** (`STRING`)
- **`end_station_name`** (`STRING`)
- **`duration_minutes`** (`INTEGER`)

## Usage

The table supports analytics across municipal bike share operations, docking station infrastructure, and rider trip activity:

- **Rider Trip Activity and Temporal Patterns**: Evaluating network-wide trip demand, trip duration distributions, and temporal trends (hourly, daily, and seasonal) using `start_time` and `duration_minutes`.
- **Docking Station Throughput and Balance**: Tracking departure volumes through `start_station_id` / `start_station_name` and arrival volumes through `end_station_id` / `end_station_name` to understand popular routes, station flow imbalances, and rebalancing requirements.
- **Fleet and Membership Analysis**: Assessing trip volume across bicycle categories using `bike_type` and rider classifications using `subscriber_type`.
- **Infrastructure Joins**: Correlating trips with docking station metadata by linking to the sibling table `bikeshare_stations`. Origin stations link directly using `start_station_id` against `bikeshare_stations.station_id` (both typed as `INTEGER`). Destination stations link via `end_station_id` against `bikeshare_stations.station_id`, noting that `end_station_id` is stored as a `STRING` and requires type alignment to match the integer station identifier.

## Table Info

`jasoneliu-joonix-test-project.austin_bikeshare_us_central1.bikeshare_trips`

- **Row count:** 2,145,499
- **Storage size:** 238.2 MiB (249,726,770 bytes)
- **Last modified:** 2025-10-03T00:29:21Z
