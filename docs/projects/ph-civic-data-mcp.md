---
title: "Check a municipality census count with PH Civic Data"
author: "Xavier"
date_created: 2026-04-19
last_updated: 2026-12-30
version: "1.0.0"
status: "Completed"
tags:
  - census
  - philippines
  - public-data
data_sources:
  - Philippine Statistics Authority Philippine Standard Geographic Code
  - Philippine Statistics Authority 2024 Census of Population
alignment: "This example helps readers trace a municipality count to the original PSA records."
---

# Check a municipality census count with PH Civic Data

The Philippine Statistics Authority counted **67,319 residents in Pateros** on 1 July 2024. The [PSA municipality table](https://psa.gov.ph/classification/psgc/municipalities/1300000000?vcode=12) shows the count and the 10-digit code `1381701000`. Use the code to check that the result describes the municipality.

## Look up Pateros by code

Start [PH Civic Data](https://github.com/xmpuspus/ph-civic-data-mcp) in a client that supports local Model Context Protocol (MCP) servers. Set the command to `uvx`. Set the argument to `ph-civic-data-mcp==1.0.0`. The census lookup does not use an API key. It calls PSA OpenSTAT over the network.

Call the tools in this order.

1. Call `resolve_ph_location` with `{"query":"Pateros"}`. Read `psgc_10digit_code` for the 10-digit code. The shorter `psgc_code` field has the older correspondence code.
2. Call `get_population_stats` with `{"psgc_code":"1381701000","year":2024}`.
3. Check the count against the [PSA municipality table][municipality].

The response links to its [OpenSTAT table][openstat]. The [PSA regional census release][census] gives the reference date.

Version 1.0.0 returns the right count and code but labels the census row's `geography_level` as `province`. The location tool and the PSA municipality table both classify Pateros as a municipality. Use those sources to check the level.

If OpenSTAT does not return a count, check the public PSA table and record that the live query failed. Keep the census date with the result so it does not read as an estimate for today.

[municipality]: https://psa.gov.ph/classification/psgc/municipalities/1300000000?vcode=12
[openstat]: https://openstat.psa.gov.ph/PXWeb/api/v1/en/DB/1A/PO_2024/0191A6DTHP8.px
[census]: https://psa.gov.ph/content/highlights-national-capital-region-ncr-population-2024-census-population-2024-popcen?vcode=132
