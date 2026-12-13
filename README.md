# ESPHome spiderfarmer_ble component

This component allows you to easily get sensor data of your SpiderFarmer GGS system.

It uses the BLE/Bluetooth protocol to get those data. While it would also support setting data it currently only allows you to get data.

Based on research done by crO' here: https://github.com/cr0ssn0tice/Spider-Farmer-GGS-Controller-MQTT/

## Tested with the following GGS devices

Please be aware, newer firmwares for all systems use encryption to no longer send the data plaintext.
Easiest is to use older firmware otherwise you need to set correct key and iv value for the AES encryption.

### SF-GGS-CB (Controller)

Confirmed working, with Firmwares:
- 3.2

### SF-GGS-PS5 (Powerstrip 5 outlets)

Confirmed working, with Firmwares:
- 1.7
- 3.14 (if correct key and iv value is provided in configuration)

### SF-GGS-PS10 (Powerstrip 10 outlets)

Confirmed working, with Firmwares:
- 2.9
- 3.14 (if correct key and iv value is provided in configuration)

### SF-GGS-LC (Light)

Connection works and system data (versions, name etc) are displayed, but data is quite different and not parsed, since the light is usually connected to a controller

With Firmwares:
- 1.5

## Configuration

You mainly need to specify the `mac_address` of your SpiderFarmer GGS and which sensors to use.

For newer firmware you also need to specify encryption key and iv.
The key / iv is specific to the product and possible firmware. Please set them matching your product.

PS5:
````
    spiderfarmer_aes_key: mKli62mtym9j6Odi
    spiderfarmer_aes_iv: h411AfTnVVusvsjE
````

PS10:
````
    spiderfarmer_aes_key: lVIlATSlxaS1btfd
    spiderfarmer_aes_iv: 84Rf7SUkinfvxNlc
````

CB:
````
    spiderfarmer_aes_key: iVi6D24KxbrvXUuO
    spiderfarmer_aes_iv: RnWokNEvKW6LcWJg#
````

LC:
````
    spiderfarmer_aes_key: BkJu61kLt3afuogT
    spiderfarmer_aes_iv: 2AKVNUbU4mvU3Elt
````

Unknown (1007, please raise a ticket to confirm which HW is using it):
````
    spiderfarmer_aes_key: FIUz0N1xrmaaso61
    spiderfarmer_aes_iv: 75YdgtITdMfiyS5x
````

Unknown (1008, please raise a ticket to confirm which HW is using it):
````
    spiderfarmer_aes_key: v04Y436txRWeHd6w
    spiderfarmer_aes_iv: 2pci13UbdjPR1blE
````

Unknown (0, please raise a ticket to confirm which HW is using it):
````
    spiderfarmer_aes_key: bt3MSw3YDM0gRdEP
    spiderfarmer_aes_iv: J4G0M9dX1f1v3fXr
````

````
esphome:
  name: "spider_sensor"

external_components:
  - source: github://smurfy/esphome-spiderfarmer_ble

esp32:
  board: esp32dev

logger:
  level: DEBUG

esp32_ble_tracker:

ble_client:
  - mac_address: "XX:XX:XX:XX:XX:XX"
    id: spidy_ble
    auto_connect: true 

spiderfarmer_ble:
  - id: spidy1
    ble_client_id: spidy_ble
    spiderfarmer_aes_key: kEyKeYkEYkeYkEYK # set the correct key!
    spiderfarmer_aes_iv: iViViViViViViViV # set the correct iv!

sensor:
  - platform: spiderfarmer_ble
    spiderfarmer_id: spidy1
    soil_temperature:
       name: "Soil temperature"
    soil_humidity:
       name: "Soil humidity"
    soil_ec:
       name: "Soil ec"
    temperature:
       name: "Temperature"
    humidity:
       name: "Humidity"
    vpd:
       name: "VPD"
    ppfd:
       name: "PPFD"
    co2:
       name: "CO2"
    light_level:
       name: "Light level"
    blower_level:
       name: "Blower level"
    fan_level:
       name: "Fan level"

binary_sensor:
  - platform: spiderfarmer_ble
    spiderfarmer_id: spidy1
    outlet1_status:
      name: "Outlet 01"
    outlet2_status:
      name: "Outlet 02"
    outlet3_status:
      name: "Outlet 03"
    outlet4_status:
      name: "Outlet 04"
    outlet5_status:
      name: "Outlet 05"
    fan_natural:
      name: "Fan Natural"
      
text_sensor:
  - platform: spiderfarmer_ble
    spiderfarmer_id: spidy1
    device_id:
      name: "Device id"
    fw_version:
      name: "Firmware version"
    hw_version:
      name: "Hardware version"
````