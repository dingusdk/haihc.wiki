## Switch

To configure switches insert this section:

    switch:
      - platform: ihc
        autosetup: True

To manually add ihc resources do:

    switch:
      - platform: ihc
        autosetup: True
        ids:
          12345: myswitch
          ....

The resource id should be a boolean resource. (On/Off)
