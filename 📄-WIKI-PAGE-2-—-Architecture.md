┌──────────────┐        ┌────────────────────┐
│ Raw Alerts    │        │ Python Enrichment   │
│ (JSON/CSV)    │──────▶│ Adds summary, recs  │
└──────────────┘        │ severity fields     │
                        └──────────┬──────────┘
                                   │
                ┌──────────────────┴──────────────────┐
                │ make_bulk.py converts to ES _bulk   │
                └──────────────────┬──────────────────┘
                                   │
                    curl upload to Elasticsearch
                                   │
                     ┌─────────────▼─────────────┐
                     │ Elasticsearch Index        │
                     │ enriched-alerts            │
                     └─────────────┬─────────────┘
                                   │
                          Kibana Data View
                                   │
                         Discover / Dashboards
