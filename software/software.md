# Software


## Node Red
Der Ordner Node-Red enthält alle Flows der Erdbeerfarm. Der Stand hier im Repo entspricht dem Stand, der im Artikel https://cvknet.de/articles/2026/03/farmflowsupdate/ geschrieben ist.


### config_flow.json


### controller_temperatur.json

Der Controllerflow verwendet zwei Exec-Nodes um über 'vcgencmd measure_temp' und 'vcgencmd measure_volts' Daten vom Raspberry Pi anzuzeigen und via MQTT zu publizieren.


### pumpen_flow.json

### reihe_1_flow.json



## Home Assistant
Der Ordner Home Assitant enthält alle Automationen, Szenen und Dashboards der Erdbeerfarm.
