To configure switches insert this section:

    switch:
      - platform: ihc
        autosetup: True

The following products will be recognized from the ihc project and autosetup is on:

* Wireless plug outlet
* Wireless relay
* Dataline plug outlet

To manually add ihc resources do:

    switch:
      - platform: ihc
        autosetup: True
        ids:
          12345: myswitch
          ....

The resource id should be a boolean resource. (On/Off)
