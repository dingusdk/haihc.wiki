To configure light insert this section:

    light:
      - platform: ihc
        autosetup: True

autosetup: True will scan the ihc project and insert all products recognized as lights. The following products will be recognized:
* Wireless lamp outlet dimmer
* Wireless dimmer
* Wireless combi dimmer 4 buttons
* Wireless lamp outlet relay
* Wireless combi relay 4 buttons
* Dataline lamp outlet

 If you want to manually add ihc resources – add the ids like this:

    light:
      - platform: ihc
        autosetup: True
        ids:
          12345: tablelight
          12346: anotherlight
          ...

In this example 12345 is ihc resource id and “tablelight” is the name it will have in HA. The ihc resource id can be a light level for dimmers or an boolean output of a relay. 