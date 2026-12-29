# APC Back-UPS RS 1500 (BR1500I) stuck on battery when AC returns

> **Status: not yet tested.** C40 is the suspected cause, based on the symptoms and on reports from other owners. It has not been replaced yet, so this is not a confirmed fix.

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

The UPS can run on AC and can switch to battery. What fails is the switch from battery back to AC.

## Suspected cause

Other owners of the RS 1500 traced similar faults to **C40 and C41** (22 µF), reportedly part of the AC detection circuit.

On this board, C41 had already been replaced with a through-hole capacitor, but C40 still looks original. The added C41 is soldered to D21 instead of one of its own pads, so that connection needs checking too.

## Where the parts are

![Main board with capacitors circled in red and relays in blue](photos/board-annotated.jpg)

Labels show the ratings of the fitted parts. The full list, with ratings to buy and close-ups, is in the [parts list (PDF)](APC_RS1500_parts_list.pdf).

## Repair plan

Before each step, unplug AC, disconnect the battery and check that every large capacitor is below 5 V DC. Close the case before each test, and use a small lamp as the load.

1. Check the C41 repair for continuity: positive leg to its original left pad, negative leg to its right pad.
2. Replace **C40** (22 µF, 25 V or higher, 105 °C, low ESR). Match the polarity of the old part. Test.
3. If the fault remains, replace **C3** and **C19**. Test.
4. Then replace **C94** and the **22 µF 400 V** capacitor near coil L2. Test.
5. Replace the other small electrolytics as maintenance.

## Results

- [ ] C41 connections checked
- [ ] C40 replaced and tested

## Sources

- [Zipstore: RS 1500 repair, C40 and C41 replaced (Russian)](https://zipstore.ru/blog/pokazatelnyy-remont-ibp-apc-back-ups-rs/)
- [VLab: BR1500I not running from mains, C41 (Russian)](https://vlab.su/viewtopic.php?f=161&t=134559)
- [Badcaps: Back-UPS RS 1500, C40 and C41](https://www.badcaps.net/forum/troubleshooting-hardware-devices-and-electronics-theory/troubleshooting-power-supplies-and-power-supply-design/11552-apc-back-ups-rs-1500-dead/page3)
- [Schneider Electric Community: RS 1500 will not come on line](https://community.se.com/t5/APC-UPS-for-Home-and-Office-Forum/RS-1500-Back-UPS-s-will-NOT-come-ON-LINE/td-p/304018)
- [Badcaps: RS 1500 LCD, failed 22 µF 400 V capacitor](https://www.badcaps.net/forum/troubleshooting-hardware-devices-and-electronics-theory/troubleshooting-power-supplies-and-power-supply-design/49075-fixed-apc-back-ups-rs-1500-lcd-br1500lcd-w-1-bad-22uf-400v-cap)

This project is not affiliated with APC or Schneider Electric.

## Licence

Photos and documentation by krcenov, licensed under [CC BY 4.0](LICENSE).
