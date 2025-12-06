1. Raw Data

Raw alerts come from:

anomaly detectors

network monitoring logs

teacher-provided dataset

Format: JSON list of alert objects.

2. Python Enrichment

The script performs 3 tasks:

✔ Adds llm_summary
✔ Adds llm_recommendations
✔ Adds llm_severity

This transforms the data into something analysts can read quickly.

3. Bulk Upload Conversion
Elasticsearch _bulk API requires this format:
{ "index": { "_index": "enriched-alerts" } }
{ "alert": "...", "llm_summary": "...", ... }

4. Elasticsearch
We created an index:
enriched-alerts

5. Kibana Visualization
We created a data view:
enriched-alerts-view

