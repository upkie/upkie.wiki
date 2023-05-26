* UPE: Unit Price Estimate (retrieved: February 2023)

| Short name         | Part name                    | Requirements              | Quantity  | UPE (USD) | Suppliers     |
|--------------------|------------------------------|---------------------------|-----------|-----------|---------------|
| battery connector  | XT90-S connector             | -                         | 1         | 1         | online retail |
| battery spring     | battery contact spring       | -                         | 2         | 0.5       | [Digi-Key](https://www.digikey.fr/en/products/detail/5205/36-5205-ND/2745874?itemSeq=376681212) |
| battery            | RYOBI 18V compatible battery | voltage: 18 V             | 1         | 30.0      | online retail |
| dc fan             | DC FAN 24V 1.8W 60x60x15mm   | -                         | 1         |           | online retail |
| heat shrink        | heat shrink tubing           | 3:1 ratio, standard sizes | - | - | online retail |
| heat shrink large  | large heat shrink tubing     | 2:1 ratio, 19 mm diameter (~10 mm shrinked) | - | - | online retail |
| hex wrench         | 17 mm RC Hex Wrench          | -                         | 1         | 1         | [3D print](https://www.printables.com/model/59120-17mm-rc-hex-wrench/comments/151854) |
| leg power cable    | female-female power cable    | length 400 mm             | 4         |           | |
| M2.5 inserts       | M2.5x4x4 heat set inserts  | M2.5, OD 4 mm, length 4 mm  | 8         | 0.02      | online retail |
| M2.5x6 screws      | M2.5 screws                  | M2.5, length 6 mm         | 4         | 0.02      | online retail |
| hex spacer         | M2x12 + 3 male hex spacer    | -                         | 4         | -         | comes with pi3hat |
| ==TBC== M2x4 screws        | M2x4 screws                  | M2, length 4 mm           | 4         | -         | comes with pi3hat |
| ==TBC== M2x6 screws        | M2x6 screws                  | M2, length 6 mm           | 4         | 0.02      | online retail |
| ==TBC== M2x8 screws        | M2x8 screws                  | M2, length 8 mm           | 10        | 0.02      | online retail |
| ==TBC== M2 inserts         | M2x4x4 heat set inserts      | M2, OD 4 mm, length 4 mm  | 10        | 0.02      | online retail |
| ==TBC== M2 screws          | M2x8 socket head screws      | M2, length 8 mm           | 10        | 0.02      | online retail |
| M3 inserts         | M3x5x4 heat set inserts      | M3, OD 5mm, length 4 mm   | 100        | 0.2      | online retail |
| M3x8 screws        | M3x8 socket head screws      | M3, length 8 mm           | 50        | 0.02      | online retail |
| M3x10 screws       | M3x10 socket head screws     | M3, length 10 mm, used in horns | 12        | 0.02      | online retail |
| M3x12 screws       | M3x12 socket head screws     | M3, length 12 mm, used in ankles  | 8        | 0.02      | online retail |
| micro-hdmi cable   | Micro-HDMI cable             | works with your monitor   | 1 | 4       | online retail |
| microSD card       | microSDXC card               | U3, V30, A2               | 1         | 20        | online retail |
| pi3hat             | mjbots pi3hat                | r4.4b+                    | 1         | 150       | [mjbots](https://mjbots.com/products/mjbots-pi3hat-r4-4b) |
| power dist         | mjbots power dist            | r4.3b+                    | 1         | 140       | [mjbots](https://mjbots.com/products/mjbots-power-dist-r4-3b) |
| qdd100             | mjbots qdd100 servo          | beta 2+                   | 4         | 540       | [mjbots](https://mjbots.com/products/qdd100-beta-3) |
| raspi              | Raspberry Pi 4 Model B       | -                         | 1         | 100       | see [raspberrypi.com](https://www.raspberrypi.com/products/raspberry-pi-4-model-b/#find-reseller) |
| raspi heat sink    | Aluminum Heatsink            | for rpi 4b+               | 1         | 5         | online retail |
| torso power cable  | male-female power cable      | length: 30 cm             | 3         | 2         | |
| terminator         | Resistor                     | 120 Ω, see [this note](https://github.com/mjbots/power_dist/blob/main/docs/reference.md#jst-ph-3-can)            | 2         | 0.1       | online retail |
| wheel              | RC 1:8 rubber tyre           | see [RC wheels](#rc-wheels) | 2 | 7   | online retail |
| wheel              | RC 1:8 rubber tyre           | see [Wheels](#wheels) | 2 | 7         | online retail |
| wheel actuator     | moteus developer kit         | r4.11+                    | 2         | 230       | [mjbots](https://mjbots.com/products/moteus-r4-11-developer-kit) |
| wheel hex coupler  | 17 mm Wheel Hex Coupler      | -                         | 2         | 1.5       | online retail |

# Optional components

| Short name         | Part name                    | Requirements              | Quantity  | UPE (USD) | Suppliers     |
|--------------------|------------------------------|---------------------------|-----------|-----------|---------------|
| RTC module         | DS3231 Chip                  | -                         | 1         | 3         | online retail |

Summing up unit price estimates multiplied by part quantities, the total price estimate for this BOM is waitforcompletebom USD.

# RC wheels

* Outer diameter: 112 mm (software default, easy to adjust)
* Inner diameter: 80 mm
* Wheel drive hex: 17 mm
* Axle hole diameter: 12 mm

Changing the outer diameter is super easy (barely an inconvenience), you will only need to update your agent's configuration. Most agents are robust to cm-wide variations of this diameter.

Changing the inner diameter, wheel drive hex or axle hole diameter will require a corresponding update to the 3D printed [wheel hub](3d_printing/legs/hollow/wheel_hub_v6.3mf). The wheel hub should be a tight fit into the wheel, which usually takes a few iterations to get right. If you select a different wheel drive hex or axle hole diameter, make sure to buy a matching hex coupler.

# Tips

- In France, RS components provides pre-crimped, 24 AWG, JST PH cables with length 300 mm.