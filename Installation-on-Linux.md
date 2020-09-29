## Prerequisites
- [Grafana 6.2.0 or higher](https://grafana.com/grafana/download)

## Installation
- ```cd $GRAFANA_PATH/data/plugins/```

- ```wget https://github.com/CorpGlory/grafana-data-exporter-panel/releases/download/0.3.6/grafana-data-exporter-panel-0.4.0.tar.gz```

- ```tar -zxvf grafana-data-exporter-panel-0.4.0.tar.gz```

- Restart grafana-server (if it is running)
  - For grafana installed via Standalone Linux Binaries:
    - Stop any running instances of grafana-server
    - Start grafana-server by:
      ```$GRAFANA_PATH/bin/grafana-server```
  - For grafana installed via Package Manager:
    - type in ```systemctl restart grafana-server```