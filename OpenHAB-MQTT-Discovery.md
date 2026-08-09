# openHAB MQTT discovery

AqualinkD publishes Home Assistant MQTT Discovery messages that can also be consumed by openHAB. A separate openHAB-specific discovery protocol is not required: openHAB's Home Assistant binding recognizes components published under the `homeassistant` MQTT prefix and groups components with the same device identifier into one Thing.

This page describes the intended setup. Component-by-component testing with a current openHAB release is tracked in [ballle98/AqualinkD#108](https://github.com/ballle98/AqualinkD/issues/108).

## Prerequisites

- A running MQTT broker, such as Mosquitto
- AqualinkD and openHAB able to connect to that broker
- The **MQTT** and **Home Assistant** bindings installed in openHAB

openHAB is an MQTT client, not the broker. Configure an MQTT Broker Thing in openHAB even if AqualinkD is already publishing successfully.

## Configure AqualinkD

Set the MQTT connection in `/etc/aqualinkd.conf`. For example:

```ini
mqtt_address=mqtt://192.0.2.10:1883
mqtt_user=your-user
mqtt_passwd=your-password
```

The topic settings do not normally need to be configured. AqualinkD defaults to:

```ini
mqtt_aq_topic=aqualinkd
mqtt_discovery_topic=homeassistant
```

Only set them when overriding those defaults. In particular, do not set `mqtt_discovery_topic` to `discovery` unless the openHAB Home Assistant Thing is manually configured to use that non-default prefix.

Restart AqualinkD after changing its configuration:

```shell
sudo systemctl restart aqualinkd
```

AqualinkD publishes retained discovery configurations when it connects to MQTT. State and command topics continue to use the `mqtt_aq_topic` prefix; with the example above they are below `aqualinkd/`.

## Configure openHAB

1. In **Settings > Add-ons**, install the MQTT and Home Assistant bindings.
2. In **Settings > Things**, add an MQTT Broker Thing for the broker used by AqualinkD.
3. Wait for background discovery or start a discovery scan from the Inbox.
4. Accept the discovered AqualinkD device from the Inbox.
5. Link the discovered channels to openHAB Items as needed.

Discovery configurations sharing AqualinkD's device identifier should be grouped into a single openHAB Thing. Examples include equipment switches, temperatures, heaters, variable-speed pumps, lights, salt-water-generator values, and chemistry sensors. Exact channel support depends on the AqualinkD equipment configuration and the openHAB binding version.

## Availability and commands

By default, device availability is published on:

```text
aqualinkd/Alive
```

The available and unavailable payloads are `1` and `0`. Most equipment follows this topic pattern:

```text
aqualinkd/Filter_Pump       # state
aqualinkd/Filter_Pump/set   # command
```

AqualinkD uses `1` for on and `0` for off. The discovery configuration tells openHAB how to translate those payloads.

## Troubleshooting

Confirm that discovery messages exist on the broker:

```shell
mosquitto_sub -h 192.0.2.10 -u your-user -P your-password \
  -t 'homeassistant/#' -v
```

Because the configurations are retained, existing messages should be printed immediately. If nothing appears:

- Check that AqualinkD reports a successful MQTT connection.
- Verify that AqualinkD and openHAB use the same broker.
- Verify that the discovery prefix is `homeassistant` in both applications.
- Restart AqualinkD to republish its discovery configurations.
- Confirm that MQTT discovery is enabled on the openHAB broker and scan the Inbox again.

### Restart openHAB after installing the Home Assistant binding

On openHAB 5.2.1, installing the Home Assistant binding into a running system may leave its embedded GraalPy runtime unavailable. The MQTT Broker Thing can be online with discovery enabled, and valid retained AqualinkD messages can exist under `homeassistant/#`, but nothing appears in the Inbox. The openHAB log then contains an error similar to:

```text
HomeAssistantPythonBridge: Error during instantiation
Caused by: java.lang.IllegalArgumentException:
Could not find option with name python.Executable.
```

Restart openHAB after installing the binding so its GraalPy dependencies start before the Home Assistant discovery service:

```shell
sudo systemctl restart openhab
```

Wait until the openHAB UI is fully available, then scan the Inbox again. If the binding still does not react to retained discovery messages:

1. Restart the Home Assistant binding by uninstalling and reinstalling it from **Settings > Add-ons > Bindings**. This is equivalent to restarting only its bundle after the GraalPy bundles are active.
2. Restart AqualinkD to publish the discovery messages again:

   ```shell
   sudo systemctl restart aqualinkd
   ```

3. Refresh the openHAB Inbox. AqualinkD should appear as one grouped device.

This recovery was verified with openHAB 5.2.1 and AqualinkD 3.1.1 Dev2. After restarting openHAB and the Home Assistant binding, a new discovery publication produced the `homeassistant:device:<broker>:AqualinkD` Inbox entry.

If the Thing is discovered but a particular channel does not work, record the openHAB and AqualinkD versions, the component type, its discovery configuration topic and payload, and its state/command MQTT traffic in [ballle98/AqualinkD#108](https://github.com/ballle98/AqualinkD/issues/108).

## References

- [openHAB Home Assistant binding](https://www.openhab.org/addons/bindings/homeassistant/)
- [openHAB MQTT binding](https://www.openhab.org/addons/bindings/mqtt/)
- [AqualinkD MQTT documentation](https://github.com/sfeakes/AqualinkD/wiki/MQTT)
