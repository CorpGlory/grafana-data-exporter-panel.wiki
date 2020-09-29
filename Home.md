# Getting started

## Prerequisites
- [Grafana 6.2.0 or higher](https://grafana.com/grafana/download)

## Installation
1. Install [grafana-data-exporter](https://github.com/CorpGlory/grafana-data-exporter/wiki/Getting-Started-Linux).
2. Install [grafana-data-exporter-panel](https://github.com/CorpGlory/grafana-data-exporter-panel/wiki/Installation-on-Linux).
3. Install [simple-json-datasource](https://github.com/CorpGlory/grafana-data-exporter-panel/wiki/Simple-JSON-Datasource-config).
4. Import [exporter dashboard template](https://github.com/CorpGlory/grafana-data-exporter-panel/blob/master/examples/dashboard.json) on `http://<YOUR_GRAFANA_URL>/dashboard/import` page.

## Usage
- Set `BACKEND_URL` dashboard variable to your `grafana-data-exporer` server URL (e.g. `http://localhost:8000`) and press Enter to apply

![image](https://user-images.githubusercontent.com/1989898/94590235-0c027a80-028f-11eb-8a6d-639af80a0338.png)

- Add metric to any panel (for example, the one with `Data` title).

![addmetric](https://user-images.githubusercontent.com/22073083/46212174-fffd1e80-c33d-11e8-8eca-5623f7d86402.PNG)

- Choose it in Exporter panel

![choosedb](https://user-images.githubusercontent.com/22073083/46201158-2611c700-c31c-11e8-8a87-6556e5779ac4.PNG)

- Click `Export`
- Select timerange

![choosedate](https://user-images.githubusercontent.com/22073083/46201199-2f9b2f00-c31c-11e8-8ce4-ccfafb2fdf00.PNG)

- Click `Add task`

![image](https://user-images.githubusercontent.com/22073083/46212248-2e7af980-c33e-11e8-983b-cd3e37e2500d.png)

- Refresh dashboard to get actual progress in Progress panel

![image](https://user-images.githubusercontent.com/1989898/46412294-c99d1600-c726-11e8-8333-8bb7a13851d8.png)