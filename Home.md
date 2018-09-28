# Getting started

Prerequisites:
- [Grafana 5.0 or higher](https://grafana.com/grafana/download)
- [simple-json-datasource](https://github.com/grafana/simple-json-datasource)
- [grafana-data-exporter](https://github.com/CorpGlory/grafana-data-exporter)

To use:
- [simple-json-datasource](https://github.com/grafana/simple-json-datasource)
- [grafana-data-exporter](https://github.com/CorpGlory/grafana-data-exporter)
- [Install panel](https://github.com/CorpGlory/grafana-data-exporter-panel/wiki/Installation-from-release)
- Configure [Simple JSON datasource](https://github.com/CorpGlory/grafana-data-exporter-panel/wiki/Simple-JSON-Datasource-config)
- Import [template dashboard](https://github.com/CorpGlory/grafana-data-exporter-panel/blob/master/examples/dashboard.json) at `http://<YOUR_GRAFANA_URL>/dashboard/import`
- Add metric to any panel (for example, the one with `Data` title)

![addmetric](https://user-images.githubusercontent.com/22073083/46201134-18f4d800-c31c-11e8-827d-2c179594084d.PNG)

- Choose it in Exporter panel

![choosedb](https://user-images.githubusercontent.com/22073083/46201158-2611c700-c31c-11e8-8a87-6556e5779ac4.PNG)

- Click `Export`
- Choose timerange

![choosedate](https://user-images.githubusercontent.com/22073083/46201199-2f9b2f00-c31c-11e8-8ce4-ccfafb2fdf00.PNG)

- Click `Add task`

![taskadded](https://user-images.githubusercontent.com/22073083/46201220-37f36a00-c31c-11e8-8d5f-25c7d6dfc945.PNG)

- Refresh dashboard to get actual progress in Progress panel