To configure binary sensors insert this section:

```yaml
# Example configuration.yaml entry
binary_sensor:
  - platform: ihc
    autosetup: True
```

When autosetup is enabled the following products will be found in the ihc project:

* Dataline magnet contacts
* Dataline Pir sensors
* Dataline Pir sensors with twilight detection
* Dataline Pir alarm sensor
* Dataline smoke detector
* Dataline gas detector
* Dataline light sensor


If you want to add something manually do it like this:

```yaml
binary_sensor:
  - platform: ihc
    autosetup: True
    ids:
      12345: 
        name: mysensor
        type: opening
        inverting: True
      12346:
            ...
```

The resource id should be a boolean resource. You can skip the inverting if you do not want to invert it (or set it to False). The different kind of sensor types can be found here at the HA site:

[Home Assistant binary sensor](https://home-assistant.io/components/binary_sensor/)

