# TWC3 Interface

The TWC3 uses a protocol buffer based API at endpoint `/tedapi/v1`, which
the web interface uses for configuration.

Using protobuf standard tooling, you can automate the configuration.

What's included:

- `wc3.proto`: a protocol buffer definition compatible with the TWC3 configuration interface
- `send.sh`: a utility that wraps `protoc` and `curl` for sending a request
- `set-charge-current.sh`: a utility that sets the max output current
- `examples/*.textproto`: sample requests and responses

## OCPP

Connect to the Wall Connector's setup Wi-Fi and run `./din.sh`. Fill in the
DIN in `examples/request-config.textproto` and read the current settings
with `./send.sh < examples/request-config.textproto`. Look for
`get_config_response.ocpp_settings`.

**Writing the full settings can erase stored OCPP credentials and
certificates.** The example assumes an unconfigured charger and an OCPP
1.6J server on a trusted LAN. It uses an unencrypted WebSocket.

Copy `examples/request-configure-ocpp.textproto` to `ocpp.textproto`.
Fill in the DIN and replace the example IP with your server's LAN address.
If you change the charge point ID, update it in the URL as well.

```sh
./send.sh < ocpp.textproto
./send.sh < examples/request-config.textproto
```

Check that the settings match, then look for a `BootNotification` from
the charger in your server logs to confirm it connected.
