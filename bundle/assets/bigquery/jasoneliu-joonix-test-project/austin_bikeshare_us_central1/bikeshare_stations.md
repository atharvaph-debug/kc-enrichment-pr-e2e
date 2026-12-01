---
type: table-context
title: bikeshare_stations
description: Context overlay for bikeshare_stations.
generated:
  by: dataplex-enrichment-agent/1.0
resource: projects/jasoneliu-joonix-test-project/locations/us-central1/entryGroups/@bigquery/entries/bigquery.googleapis.com/projects/jasoneliu-joonix-test-project/datasets/austin_bikeshare_us_central1/tables/bikeshare_stations
sources:
- id: '1'
  resource: about:sanitized
  title: 'table metadata: jasoneliu-joonix-test-project.austin_bikeshare_us_central1.bikeshare_stations'
links:
  dataplex-types.global.reference:
  - target: jasoneliu-joonix-test-project.austin_bikeshare_us_central1.bikeshare_stations
    id: projects/jasoneliu-joonix-test-project/locations/us-central1/entryGroups/@bigquery/entries/bigquery.googleapis.com/projects/jasoneliu-joonix-test-project/datasets/austin_bikeshare_us_central1/tables/bikeshare_stations
x-kcmd:
  v: 1
  entryId: assets/bigquery/jasoneliu-joonix-test-project/austin_bikeshare_us_central1/bikeshare_stations
  name: assets/bigquery/jasoneliu-joonix-test-project/austin_bikeshare_us_central1/bikeshare_stations
  entryType: projects/dataplex-types/locations/global/entryTypes/document
  parentEntry: projects/jasoneliu-joonix-test-project/locations/us-central1/entryGroups/atharva-github-pr-e2e/entries/assets/bigquery/jasoneliu-joonix-test-project/austin_bikeshare_us_central1
  aspects:
    dataplex-types.global.document:
      job:
        name: enrichment-agent/enrich-ae07c1974cec4e42
        runTime: '2026-12-01T20:02:03Z'
  links:
    dataplex-types.global.reference:
    - target: jasoneliu-joonix-test-project.austin_bikeshare_us_central1.bikeshare_stations
      id: projects/jasoneliu-joonix-test-project/locations/us-central1/entryGroups/@bigquery/entries/bigquery.googleapis.com/projects/jasoneliu-joonix-test-project/datasets/austin_bikeshare_us_central1/tables/bikeshare_stations
---
# bikeshare_stations Overview

Each record captures station identifiers, location and naming details, operational status, physical dock capacities, power configurations, and city administrative metadata [1]. It serves as the primary station dimension table for tracking infrastructure assets and analyzing trip activity in conjunction with bike share trip records.

## Purpose

The table documents municipal bike share docking station infrastructure, tracking operational status, capacity, and physical layout across city locations [1]. It enables asset tracking, station status monitoring, and spatial analysis of bike share operations and station network coverage [1].

## Columns & Metrics

- **`station_id`** (`INTEGER`)
- **`name`** (`STRING`)
- **`status`** (`STRING`)
- **`address`** (`STRING`)
- **`alternate_name`** (`STRING`)
- **`city_asset_number`** (`INTEGER`)
- **`property_type`** (`STRING`)
- **`number_of_docks`** (`INTEGER`)
- **`power_type`** (`STRING`)
- **`footprint_length`** (`INTEGER`)
- **`footprint_width`** (`FLOAT`)
- **`notes`** (`STRING`)
- **`council_district`** (`INTEGER`)
- **`modified_date`** (`TIMESTAMP`)

## Usage

This table functions as the central station dimension table within the bike share dataset.

## Table Info

`jasoneliu-joonix-test-project.austin_bikeshare_us_central1.bikeshare_stations`

- **Row count:** 102
- **Storage size:** 12.9 KiB (13,163 bytes)
- **Last modified:** 2025-10-03T00:29:27Z
