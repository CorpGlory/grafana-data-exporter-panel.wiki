# Getting started

Prerequisites:
- [Grafana 5.0 or higher](https://grafana.com/grafana/download)
- [simple-json-datasource](https://github.com/grafana/simple-json-datasource)
- [grafana-data-exporter](https://github.com/CorpGlory/grafana-data-exporter)

To use:
- [Install panel](https://github.com/CorpGlory/grafana-data-exporter-panel/wiki/Installation-from-source)
- Configure [Simple JSON datasource](https://github.com/CorpGlory/grafana-data-exporter-panel/wiki/Simple-JSON-Datasource-config)
- Import [template dashboard](https://github.com/CorpGlory/grafana-data-exporter-panel/blob/master/examples/dashboard.json) at `http://<YOUR_GRAFANA_URL>/dashboard/import`
- Add metric to any panel (for example, the one with `Data` title)
- Choose it in Exporter panel
- Click `Export`
- Choose timerange
- Click `Add task`
- Refresh dashboard to get actual progress in Progress panel