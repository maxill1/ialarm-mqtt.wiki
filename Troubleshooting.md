# Troubleshooting

ialarm-mqtt is based on these components:
- sends commands to the alarm panel and parses the responses using [node-ialarm](https://www.npmjs.com/package/ialarm) which is based on the TCP protocol reverse engineered by [wildstray](https://github.com/wildstray/meian-client)
- send and receive data via [mqtt](https://www.npmjs.com/package/mqtt)
- exposes alarm, sensors and switches to Home assistant using [MQTT Discovery](https://www.home-assistant.io/integrations/mqtt/#mqtt-discovery)

## mqtt
Make sure that you configured ialarm-mqtt to use the correct the ip, port, username and password (if required) of your mqtt broker.
references:
- https://mosquitto.org/
- https://github.com/home-assistant/addons/blob/master/mosquitto/DOCS.md

## node-ialarm
node-ialarm exposes a [cli](https://github.com/maxill1/node-ialarm#cli) that can be used to check a single command and its response.

### testing commands with meian-cli
Install **nodejs LTS** version: https://nodejs.org/en/ than run the following command in a terminal (please edit host, username and password):

```
npx meian-cli -c GetByWay  -c GetZone -s 192.168.1.81 -u MyUsername -p MyPassword 
```
You can add more commands using option **-c** followed by a **command name**, in the previous example we used **GetByWay** and **GetZone**.

Common commands are:
- GetZone
- GetLog
- GetNet
- GetByWay
- SetByWay
- GetAlarmStatus
- SetAlarmStatus
Some panel expose more "areas" (Focus FC-7688Plus) and can send and receive these commands:
- GetArea 
- SetArea

For more info con **commands** see [node-ialarm commands page](https://github.com/maxill1/node-ialarm/blob/master/Commands.md).

For more cli **options** see [node-ialarm cli page](https://github.com/maxill1/node-ialarm#cli)

#### dump responses
To check what data your alarm is exposing (**encrypted** messages, decoded **xml**, **raw** json and "**formatted**" json) you can execute meian-cli with **-o** option. This will **save all the responses to a json file** (please edit host, username and password):

```
npx meian-cli -c GetNet -c GetAlarmStatus -c GetZone -c GetByWay -c SetByWay(1,true) -c GetLogs -s 192.168.1.81 -u MyUsername -p MyPassword -o /MyFolder/dump.json
```




