1. Install Elasticsearch & Kibana

2. Edit elasticsearch.yml and disable xpack security
xpack.security.enabled: false
xpack.security.enrollment.enabled: false
xpack.security.http.ssl.enabled: false
xpack.security.transport.ssl.enabled: false

http.host: 0.0.0.0

3. Start Services

Open two PowerShell windows:

Window 1 – Start Elasticsearch

cd C:\ELK\elasticsearch-8.x\bin
.\elasticsearch.bat

cd C:\ELK\kibana-8.x\bin
.\kibana.bat

4. Run the Enrichment Script

cd IDS/scripts
python enrich_alerts.py

5. Convert to Bulk Format
python make_bulk.py

6. curl.exe -X POST "http://localhost:9200/enriched-alerts/_bulk" ^
-H "Content-Type: application/x-ndjson" ^
--data-binary "@enriched_alerts_bulk.jsonl"

7. Create the Kibana Data View

In Kibana:

Go to Discover

Click Create data view

Name: enriched-alerts-view

Index pattern: enriched-alerts*

No timestamp → leave blank

Save