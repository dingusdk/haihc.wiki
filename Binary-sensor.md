To configure binary sensors insert this section:

    binary_sensor:
      - platform: ihc
        autosetup: True

The autosetuo should find Pit sensors and magnet contacts. if you want to add something manually do it like this:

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

The resource id should be a boolean resource. You can skip the inverting if you do not want to invert it (or set it to False). The different kind of sensor types can be found here at the HA site:

[Home Assistant binary sensor](https://home-assistant.io/components/binary_sensor/)

If you only want to specify the name - you can like do the other components id: name