To configure IHC switches insert this section:

```yaml
    switch:
      - platform: ihc
        autosetup: True
```
The following products will be recognized from the ihc project if autosetup is enabled:

* Wireless plug outlet
* Wireless relay
* Dataline plug outlet

To manually add ihc resources do:

```yaml
    switch:
      - platform: ihc
        autosetup: True
        ids:
          12345: myswitch
          ....
```
The resource id should be a boolean resource. (On/Off)
