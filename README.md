# jbd-bms-ble
ESPHome component to monitor and control a JBD-BMS via UART-TTL or BLE  

**forked from https://github.com/syssi/esphome-jbd-bms/blob/main/esp32-ble-example.yaml**

## What i have modified:
Simply i've added ESPNOW Communication tnx to Claude. 

## Protocol

See [Jiabaida.communication.protocol.pdf](docs/Jiabaida.communication.protocol.pdf)

## Installation

You can install this component with [ESPHome external components feature](https://esphome.io/components/external_components.html) like this:
```yaml
external_components:
  - source: github://syssi/esphome-jbd-bms@main
```

or just use the `esp32-example.yaml` as proof of concept:

```bash
# Install esphome
pip3 install esphome

# Clone this external component
git clone https://github.com/syssi/esphome-jbd-bms.git
cd esphome-jbd-bms

# Create a secrets.yaml containing some setup specific secrets
cat > secrets.yaml <<EOF
wifi_ssid: MY_WIFI_SSID
wifi_password: MY_WIFI_PASSWORD

mqtt_host: MY_MQTT_HOST
mqtt_username: MY_MQTT_USERNAME
mqtt_password: MY_MQTT_PASSWORD

# Required for the BLE examples only. Use the MAC address of your BMS.
# The esp32-ble-example-multiple-devices.yaml additionally expects a bms1_mac_address.
bms0_mac_address: 70:3e:97:07:c0:3e
bms1_mac_address: 70:3e:97:07:c0:3f
EOF

# Validate the configuration, create a binary, upload it, and start logs
# If you use an esp8266 run the esp8266-example.yaml
esphome run esp32-example.yaml

# To monitor a JBD-BMS via Bluetooth Low Energy run the esp32-ble-example.yaml
# instead. Set bms0_mac_address in your secrets.yaml to your BMS' MAC address.
esphome run esp32-ble-example.yaml

# A LIONTRON NG battery broadcasts its values in its BLE advertisements.
# The esp32-liontron-ble-adv-example.yaml decodes them without a connection.
esphome run esp32-liontron-ble-adv-example.yaml
```




```

