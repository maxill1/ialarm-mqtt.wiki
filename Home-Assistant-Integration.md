# Enable discovery
To use home assistant make sure that discovery is enabled in config.json:

"hadiscovery": {
    "enabled" : true
   [...other properties]
}

# Custom sensor (template)
every binary_sensor reports this data (example: binary_sensor.zona_1_ingresso):

```
alarm: false
bypass: false
fault: false
id: 1
lastChecked: '2021-02-17T16:05:49.290Z'
lowbat: false
message: OK
name: Ingresso
ok: true
open: false
problem: false
status: '0'
type: Ritardata
friendly_name: Zona 1 Ingresso
device_class: door
```
you can use [home assistant template sensors](https://www.home-assistant.io/integrations/binary_sensor.template/) to define a sensor o binary_sensor you may need:
```
binary_sensor:
  - platform: template
    sensors:
      sun_up:
        friendly_name: "Door Battery"
        value_template: >-
          {{ state_attr('binary_sensor.zona_1_door', 'lowbat')}}
```

# Alarm last event
sensor.ialarm_last_event reports the last event (that you can check in the alarm webui).
Usually this is a string with date that reports:
* alarm trigger/cancel/armed/disarmed
* sensor error (connectivity problem)
* sensor tamper
* sensor battery low
* power line failure

You can use it in an automation to send the content via telegram, [HA notifications](https://www.home-assistant.io/integrations/notify/), etc.

# Entities card:

To check if a sensor is reporting activity (open, error, battery low, etc) you can configure on lovelace an entity-filter

```
card:
  show_header_toggle: false
  title: Sensors reporting OPEN
  type: entities
entities:
  - binary_sensor.zona_1_name
  - binary_sensor.zona_2_name
  - binary_sensor.zona_3_name
  - binary_sensor.zona_4_name
  - binary_sensor.zona_5_name
  - binary_sensor.zona_6_name
  - binary_sensor.zona_7_name
  - binary_sensor.zona_8_name
  - binary_sensor.zona_9_name
  - binary_sensor.zona_10_name
show_empty: false
state_filter:
  - 'on'
type: entity-filter
```
