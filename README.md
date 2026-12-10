# UnDual-SIM_Docs
SIM Interposer / HyperSIM for legacy au by KDDI feature phones | Documentation

After 17 years (since the first MSM7500 supporting GSM, S001 released in 2009), the SIM interposer / HyperSIM for au feature phones (aka garakei or ガラケー)—[UnDual-SIM](#undual-sim) is finally here! With that, au feature phones can now make GSM calls. [Unlock AirLock](#airlock-unlock-tools), then it works right away. It's such a shame that CMCC's GSM network is being shut down...
<table align="center">
  <tr>
    <td align="center">
      <img src="assets/X-RAY.jpg" width="240" alt="Toshiba X-RAY(TSX06)" />
    </td>
    <td align="center">
      <img src="assets/X-RAY_Talking.jpg" width="240" alt="Toshiba X-RAY(TSX06) Talking" />
    </td>
    <td align="center">
      <img src="assets/X-RAY_Profile.jpg" width="240" alt="Toshiba X-RAY(TSX06) Profile" />
    </td>
  </tr>
</table>
<div align="center">
    Demo: Toshiba X-RAY (TSX06)
</div>

# UnDual-SIM
A project derived from [au Dual-SIM](#au-dual-sim), integrates a 仮想 (virtual) au IC Card (simulated by the C8051F300 MCU) instead of a real physical one. The firmware contains essential files that an au garakei reads, and switches to the physical GSM SIM Card once the phone changes to DF_GSM (7F20). Thus bypassing the 0010 error that the phone shows when inserting a GSM SIM Card that doesn't have DF_CDMA (7F25), and letting the phone utilize the GSM SIM Card, connect to a GSM BTS and make calls. It also works on non-GSM au garakei as a simulated au IC Card (because of VPP being shorted to GND, PRISMOID KYX03 and some other models might not work). UnDual-SIM requires au garakei [AirLock unlocked](#airlock-unlock-tools).
<p align="center">
    <img src="assets/UnDual-SIM.jpg" width="360" alt="UnDual-SIM">
</p>

# au Dual-SIM
The original concept, uses two physical cards: an au IC Card and a GSM SIM Card. It switches between the two cards, switching to the au IC Card when the phone changes to MF (3F00) or DF_CDMA (7F25), and to the GSM SIM Card when the phone changes to DF_GSM (7F20). Thus letting the phone utilize the GSM SIM Card just like [UnDual-SIM](#undual-sim). au Dual-SIM doesn't require au garakei [AirLock unlocked](#airlock-unlock-tools), but requires the original au IC Card that was bound to this specific phone.
<p align="center">
    <img src="assets/au_Dual-SIM_Test_Board.jpg" width="360" alt="au_Dual-SIM Test Board">
</p>

---
The overall idea, architecture, PCB layout, testing and debugging were done by the author. AI was utilized for code generation under human guidance and verification. All firmware has been validated on physical hardware.

## Demo Video
- [Demo video (YouTube)](https://www.youtube.com/shorts/Onhr16qJG0w)
- [Demo video (Bilibili)](https://www.bilibili.com/video/BV1YPxt6eEoh)

## Purchase Links
If you wanna support my work or don't wanna DIY, here are the links. I'll build one by hand for you once you place an order. They're on Xianyu (Chinese second-hand market, aka Goofish), so if you live abroad, maybe use a proxy service or DM me on Discord (@WN3DL) for custom requests (please include a note with your request, friend requests without a note will be ignored).
- [UnDual-SIM (FPCA)](https://www.goofish.com/item?id=1097971144084)
- ~~[au Dual-SIM Test Board (PCBA)](https://www.goofish.com/item?id=1072101353288)~~ Not recommended

## Backstory
I started working on this project around the middle of May, 2026. You can read the full story in [BACKSTORY.md](./BACKSTORY.md).

## Equipment and Tools
- USB to TTL Module (for firmware upload; I used a CP2102 one)
- C2 Programmer (for flashing the bootloader)
- FX2 Development Board (used as a logic analyzer)

## Repositories
- [UnDual-SIM_Docs](https://github.com/WN3DL/UnDual-SIM_Docs)
- [UnDual-SIM_Firmware](https://github.com/WN3DL/UnDual-SIM_Firmware)
- [UnDual-SIM_Hardware](https://github.com/WN3DL/UnDual-SIM_Hardware)
- [au_Dual-SIM_Firmware](https://github.com/WN3DL/au_Dual-SIM_Firmware)
- [au_Dual-SIM_Hardware](https://github.com/WN3DL/au_Dual-SIM_Hardware)
- [C8051F300_encUART_Bootloader](https://github.com/WN3DL/C8051F300_encUART_Bootloader)
- [au-IC-Card-Tools](https://github.com/WN3DL/au-IC-Card-Tools)
- [sigrok_iso7816](https://github.com/WN3DL/sigrok_iso7816)

### AirLock Unlock Tools
AirLock, aka 回線ロック, Level 2 Lock, L2 Lock or original card lock.

An au garakei will bind to the first au IC Card inserted, unless unlocked or unbound.
- [aurokku-rs](https://github.com/lazybri/aurokku-rs)
- [auRokku](https://github.com/saga0324/auRokku)

## Hardware
<table align="center">
  <tr>
    <td align="center">
      <img src="assets/au_Dual-SIM_Test_Board_PCB.png" width="240" alt="au Dual-SIM Test Board PCB" />
    </td>
    <td align="center">
      <img src="assets/UnDual-SIM_FPC.png" width="240" alt="UnDual-SIM FPC" />
    </td>
  </tr>
</table>
<div align="center">
    PCB, FPC Designs
</div>

---
Pinout:
<p align="center">
    <img src="assets/C8051F300_Pinout.png" width="360" alt="C8051F300 QFN-11 Pinout Diagram">
</p>

| MCU Pin No. | MCU Pin Func. |  Net / Signal   |
| :---------: | :-----------: | :-------------: |
|      1      |   VREF/P0.0   |    I/O_Phone    |
|      2      |     P0.1      |    RST_Phone    |
|      3      |      VDD      |     VCC (1)     |
|      4      |  XTAL1/P0.2   |     CLK (1)     |
|      5      |  XTAL2/P0.3   |     I/O_au      |
|      6      |     P0.4      | RST_au/Tx (BL)  |
|      7      |     P0.5      | I/O_GSM/Rx (BL) |
|      8      |   C2CK/RST    |      C2CK       |
|      9      |  P0.6/CNVSTR  |     RST_GSM     |
|     10      |   C2D/P0.7    |     C2D/BL      |
|     11      |      GND      |     GND (1)     |

(1) = Shared across the phone, MCU, and both cards (UnDual-SIM only has GSM SIM Card).

UnDual-SIM Specific Pinout:
| MCU Pin No. | MCU Pin Func. |  Net / Signal   |          FPC Contact           |
| :---------: | :-----------: | :-------------: | :----------------------------: |
|      5      |  XTAL2/P0.3   |        /        |               NC               |
|      6      |     P0.4      |     Tx (BL)     |         Phone RFU (C4)         |
|      7      |     P0.5      | I/O_GSM/Rx (BL) | Card I/O (C7) & Phone RFU (C8) |
|      8      |   C2CK/RST    |      C2CK       |               TP               |
|     10      |   C2D/P0.7    |     C2D/BL      |         Phone VPP (C6)         |

---
**`au Dual-SIM Test Board PCB`**: Any thickness, I used 1.6mm as usual.

**`UnDual-SIM FPC`**: 0.11mm thickness.

**`UnDual-SIM Test PCBs`**: 1.2mm thickness.

**`Probe and Dimple Board`** is for making dimples and probing (you can also flash firmware using this). Use 2.54mm pin headers and two PCBs for making dimples, with 4 screws and some nuts to align and press the headers into the FPC (3D printing or metal CNC would be a much better idea). The FPC itself is about 0.1-0.11mm, dimples' thickness (including the FPC) 0.2-0.25mm would be enough.
<p align="center">
    <img src="assets/Probe_and_Dimple_Board.jpg" width="360" alt="Probe and Dimple Board">
</p>

**`Update and Test Board`** is for flashing or updating firmware, also supports FPC extension cable just like au Dual-SIM Test Board. You don't need that pogo pin if you don't plan to use C2 programmer with this board (i.e., only UART flashing with bootloader already flashed). You need to cut a bit of the SIM card holder to fit in a pogo pin for the TP.
<table align="center">
  <tr>
    <td align="center">
      <img src="assets/Update_and_Test_Board_1.jpg" width="360" alt="Update and Test Board" />
    </td>
    <td align="center">
      <img src="assets/Update_and_Test_Board_2.jpg" width="360" alt="Update and Test Board" />
    </td>
  </tr>
</table>

## Firmware
**Keil C51** (using default options) is recommended for building all the firmware and bootloader.
To build an application for this bootloader, you need to include a modified STARTUP.A51 (change `CSEG AT 0` to `CSEG AT 200H`), and set the following options:
1. Target, Off-chip Code memory, Eprom, Start: `0x200`, Size: `0x1E00`
2. C51, tick `Interrupt vectors at address: 0x200`
3. BL51 Locate, untick `Use Memory Layout from Target Dialog`, Code Range: `0x200`

**`UnDual-SIM Firmware`**: Firmware for UnDual-SIM, only uses one physical card (GSM). Compatible with au Dual-SIM Test Board.

**`au Dual-SIM Firmware`**: Firmware for au Dual-SIM Test Board, uses two physical cards.

**`au Dual-SIM Passthrough Firmware`**: Firmware for au Dual-SIM Test Board, it's for testing and debugging, only uses one physical card (au). It only alters the third byte of ATR (TA1) to 0x11 for slow speed (other two firmwares also do this), and transparently forwards all communications between the phone and card.

**`C8051F300 encUART Bootloader`**: Compatible with both UnDual-SIM and au Dual-SIM Test Board. [More Info](https://github.com/WN3DL/C8051F300_encUART_Bootloader)

## License
Licensed under **CC BY-SA 4.0**. See [LICENSE](./LICENSE) for details.
