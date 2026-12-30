# APC Back-UPS RS 1500 (BR1500I) stuck on battery when AC returns

> **Status: fixed.** Replacing four 22 µF capacitors, **C40, C41, C3 and C19**, solved the fault. They were replaced together, so it is not known which one had failed.

> [!CAUTION]
> This board carries mains voltage and has capacitors rated up to 450 V. They can hold a lethal charge after the UPS is unplugged. Do not attempt this without experience with mains equipment.

## Symptoms

| Situation | Result |
|---|---|
| Started with AC and battery connected | Runs on battery |
| AC only, no battery | Runs on AC |
| Battery connected while running on AC | Stays on AC |
| AC then unplugged | Switches to battery correctly |
| AC plugged back in | **Stays on battery** |

The UPS can run on AC and can switch to battery. What failed was the switch from battery back to AC.

## Fix

Replace these four capacitors with **22 µF, 25 V or higher, 105 °C, low ESR** electrolytics:

| Position | Original part |
|---|---|
| C40 | 22 µF 16 V, SMD |
| C41 | Already replaced on this board with a 22 µF 16 V through-hole part |
| C3 | 22 µF 16 V, SMD |
| C19 | 22 µF 16 V, SMD |

This repair used Panasonic FC 22 µF 50 V through-hole capacitors.

C40 and C41 are the most likely cause. Other RS 1500 owners traced similar faults to them, and they are reportedly part of the AC detection circuit.

## After the repair

![The four new capacitors, C40, C41, C3 and C19, circled on the board](photos/after-repair.jpg)

In this photo the legs are bare and the bodies are loose. Insulate the legs and secure the bodies before closing the case.

## Where the parts are

![Main board with capacitors circled in red and relays in blue](photos/board-annotated.jpg)

This photo was taken before the repair, and the labels show the ratings of the parts fitted then. The full list, with ratings to buy and close-ups, is in the [parts list (PDF)](APC_RS1500_parts_list.pdf).

## How to do it

1. Unplug AC, disconnect the battery and check that every large capacitor is below 5 V DC.
2. Note the polarity of each old capacitor. The dark mark or stripe is negative.
3. Remove the old capacitors. Heat the pads alternately and do not pull, because the pads lift easily.
4. Fit the new ones with the same polarity. If you use through-hole parts, keep the legs short, insulate them and secure the body.
5. Close the case and test with a small lamp as the load: unplug AC, wait, then plug it back in. The UPS should return to AC.

The other capacitors and the relays in the parts list are optional maintenance. They were not needed for this fix.

## Sources

- [Zipstore: RS 1500 repair, C40 and C41 replaced (Russian)](https://zipstore.ru/blog/pokazatelnyy-remont-ibp-apc-back-ups-rs/)
- [VLab: BR1500I not running from mains, C41 (Russian)](https://vlab.su/viewtopic.php?f=161&t=134559)
- [Badcaps: Back-UPS RS 1500, C40 and C41](https://www.badcaps.net/forum/troubleshooting-hardware-devices-and-electronics-theory/troubleshooting-power-supplies-and-power-supply-design/11552-apc-back-ups-rs-1500-dead/page3)
- [Schneider Electric Community: RS 1500 will not come on line](https://community.se.com/t5/APC-UPS-for-Home-and-Office-Forum/RS-1500-Back-UPS-s-will-NOT-come-ON-LINE/td-p/304018)
- [Badcaps: RS 1500 LCD, failed 22 µF 400 V capacitor](https://www.badcaps.net/forum/troubleshooting-hardware-devices-and-electronics-theory/troubleshooting-power-supplies-and-power-supply-design/49075-fixed-apc-back-ups-rs-1500-lcd-br1500lcd-w-1-bad-22uf-400v-cap)

This project is not affiliated with APC or Schneider Electric.

## Licence

Photos and documentation by krcenov, licensed under [CC BY 4.0](LICENSE).
