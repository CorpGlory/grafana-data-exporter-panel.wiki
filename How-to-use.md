Prerequisites:
- [Grafana 5.0 or higher](https://grafana.com/grafana/download)
- [simple-json-datasource](https://github.com/grafana/simple-json-datasource)
- [grafana-data-exporter](https://github.com/CorpGlory/grafana-data-exporter)

To use:
- [Install panel](https://github.com/CorpGlory/grafana-data-exporter-panel/wiki/Installation)
- Import [template dashboard](https://github.com/CorpGlory/grafana-data-exporter-panel/blob/master/examples/dashboard.json) (http://<YOUR_GRAFANA_URL>/dashboard/import)
- Add metric to any panel (for example, the one with `Data` title)
- Choose it in exporter panel
- Click `Export`
- Choose timerange
- Click `Add task`
- Refresh dashboard to get actual progress in panel with `Progress` title