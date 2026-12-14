# FlightController REV5: design notes

STM32H743 flight controller for a 6S multirotor, running ArduPilot. It has two IMUs, a barometer, CAN, microSD logging and an on-board 5 V / 4.5 A supply.

| | |
|---|---|
| **Status** | Layout complete, not yet built or powered |
| **Board** | 46 × 46 mm, 4 layers, 30.5 × 30.5 mm mounting holes (3.2 mm) |
| **Input** | 6S LiPo, 25.2 V max, through the ESC connector |
| **MCU** | STM32H743VIT6, LQFP100, 8 MHz crystal |
| **Parts** | 158 (63 top, 95 bottom) |
| **Firmware** | ArduPilot, custom `ThesisH743` target |
| **Based on** | PCB saved 2026-12-14, netlist exported 2026-12-11 |

> [!WARNING]
> **Do not fit R15.** R14 and R15 are both 0 Ω. Fitting both shorts the VCC pin of U2 to ground, and the board will not start. See [Open issues](#open-issues).

## Contents

- [System overview](#system-overview)
- [Power](#power)
- [MCU](#mcu)
- [Sensors](#sensors)
- [Interfaces](#interfaces)
- [LEDs and buzzer](#leds-and-buzzer)
- [PCB layout](#pcb-layout)
- [Firmware](#firmware)
- [Open issues](#open-issues)
- [Bring-up](#bring-up)

## System overview

```mermaid
flowchart LR
    ESC[ESC1 pin 8<br/>6S battery] --> F1[F1 4 A fuse] --> VP[VBAT_6S_PROT]
    VP --> VTX[VTX1]
    VP --> U2[U2 LM65645<br/>5 V buck] --> BEC[+5V_BEC]
    BEC --> IC1[IC1 TPS25947<br/>eFuse] --> PER[+5V_PERIPH]
    BEC --> U3[U3 TPS2116<br/>power mux]
    USB[USB-C VBUS] --> U3
    U3 --> COMB[+5V_COMB]
    COMB --> B1[B1 AP62300T<br/>3.3 V buck] --> BUCK[+3V3_BUCK]
    COMB --> U4[U4 LP5907<br/>3.3 V LDO] --> CLEAN[+3V3_CLEAN]
    PER --> CONN[Connectors, CAN,<br/>RGB LEDs, buzzer]
    BUCK --> MCU[MCU, microSD,<br/>CAN I/O, SWD]
    CLEAN --> SENS[IMUs, barometer]
```

Three choices shape the power tree:

- **Connectors have their own 5 V rail.** A shorted GPS or stalled servo trips the eFuse on `+5V_PERIPH`. The MCU is on a separate branch.
- **Sensors have their own 3.3 V rail.** An LDO feeds them, so they do not share a supply with the MCU and SD card.
- **USB powers the logic only.** The MCU, SD card and sensors run on the bench without a battery. The connectors, CAN transceiver, RGB LEDs and buzzer do not.

### Schematic sheets

| Sheet | Contents |
|---|---|
| `FlightController` | Top level |
| `Power` | Input protection, 5 V buck, eFuse, power mux, 3.3 V rails |
| `MCU` | STM32H743, clock, reset and boot, voltage sensing, status LEDs |
| `Sensors` | ICM-42688-P, BMI088, BMP581 |
| `COMMS` | Connectors and their ESD protection |
| `CANBUS` | TJA1057 transceiver |
| `LED+BUZZER` | RGB LED chain and buzzer driver |
| `microSD+USB` | Card socket and USB-C |

## Power

### Rails

| Rail | Source | Limit | Loads |
|---|---|---|---|
| `VBAT_6S_PROT` | Battery through F1 | 4 A fuse; ESC1 contact is rated about 1 A | U2, VTX1, voltage sense |
| `+5V_BEC` | U2 | 4.5 A (U2); L1 is listed at 4 A | IC1, U3 |
| `+5V_PERIPH` | IC1 | 4.84 A eFuse threshold | Connectors, CAN, RGB LEDs, buzzer |
| `+5V_COMB` | U3 | 2.5 A | B1, U4 |
| `+3V3_BUCK` | B1 | 2.5 A, set by L2 | MCU, microSD, CAN I/O, SWD |
| `+3V3_CLEAN` | U4 | 250 mA | IMUs, barometer |

### Battery input

Power enters on ESC1 pin 8, then passes F1 (4 A). D4 (SMF26A) clamps transients. Its 26 V standoff is just above a full 6S pack at 25.2 V. The input capacitors C25–C28 are rated for 100 V.

There is **no reverse-polarity protection and no bulk electrolytic** on this revision. An earlier revision had a P-channel MOSFET and a 100 µF capacitor. In its hot-plug simulation, the rail reached 39 V without that capacitor. REV5 has not been simulated again. U2 is a 65 V part, but the video transmitter on VTX1 sees the same spikes.

### 5 V buck (U2, LM65645)

| Setting | How | Result |
|---|---|---|
| Output voltage | FB tied to VCC | Fixed 5 V, no divider |
| Switching frequency | RT tied to VCC | 400 kHz |
| Mode | R14 to VCC | Forced PWM: constant frequency, spread spectrum off |
| Enable | EN tied to the input | Starts when the input exceeds about 3.5 V |
| Power good | R10, 100 kΩ to VCC | Not connected to the MCU |

Forced PWM keeps the switching noise at one known frequency, at the cost of light-load efficiency. Fitting R15 **instead of** R14 selects AUTO mode.

Inductor ripple with L1 = 8.2 µH at 25.2 V:

```
ΔI = Vout × (Vin − Vout) / (Vin × L × f)
   = 5 × 20.2 / (25.2 × 8.2 µH × 400 kHz) = 1.22 A
Peak at 4.5 A load = 4.5 + 1.22 / 2 = 5.1 A
```

This is below U2's minimum high-side current limit of 5.4 A. L1 is listed at 4 A DC, so treat **4 A as the continuous limit** of the 5 V supply.

### eFuse (IC1, TPS259472A)

| Function | Parts | Value |
|---|---|---|
| Current limit | R12 = 750 Ω | 4.84 A |
| Undervoltage lockout | R11 = 261 kΩ, R13 = 100 kΩ | On at 4.42 V, off at 4.03 V |
| Overvoltage clamp | OVCSEL open | 5.7 V setting |
| Soft start | DVDT open | Fastest turn-on |
| Overcurrent blanking | ITIMER open | Fastest response |
| After a fault | "A" variant | Retries automatically |

The 4.84 A threshold is higher than the 4.5 A that U2 can supply. A heavy overload can therefore pull down `+5V_BEC`, and the logic with it, before the eFuse limits. **R12 = 909 Ω** sets about 4.0 A (`I ≈ 3630 / R`) and fixes this.

### Power mux (U3, TPS2116)

U3 selects between USB and the 5 V buck. MODE is tied to USB VBUS, which gives **USB priority**:

```
USB selected when VBUS > 1.0 V × (330 k + 100 k) / 100 k ≈ 4.3 V   (3.96–4.64 V over tolerance)
```

With both sources connected, the logic runs from USB and the connectors run from the battery. The status output is only pulled up by R16. The MCU cannot read it.

### 3.3 V rails

**B1 (AP62300T)** makes `+3V3_BUCK` from R18 = 33.2 kΩ and R21 = 10 kΩ:

```
Vout = 0.763 × (1 + 33.2 / 10) = 3.30 V
```

> [!IMPORTANT]
> B1 must be the **"T" version**. The standard AP62300 has a 0.8 V reference and would give 3.46 V with the same resistors.

**U4 (LP5907)** makes `+3V3_CLEAN` from `+5V_COMB`. The datasheet lists 82 dB supply rejection at 1 kHz. Rejection falls at higher frequencies, so layout still matters near the switching regulators.

### Voltage and current sensing

| Signal | Pin | Circuit | Scale |
|---|---|---|---|
| `VBAT_SENSE` | PC0 | R1 100 kΩ / R3 10 kΩ, C16 100 nF | ×11: 25.2 V reads 2.29 V, full scale 36.3 V, filter about 175 Hz |
| `CURR_SENSE` | PC1 | Direct from ESC1 pin 6, C15 100 nF | Set by the ESC |
| `USB_VBUS_SENSE` | PC13 | R8 33 kΩ / R9 82 kΩ | 3.57 V at 5 V VBUS |

## MCU

- **Clock:** 8 MHz crystal Y1 with 25 pF load capacitors. With about 5 pF of stray capacitance that gives 17.5 pF, against the specified 18 pF.
- **Analog supply:** VDDA and VREF+ share `+VREF`, fed from `+3V3_BUCK` through R2 (0 Ω). R2 can be replaced by a ferrite bead or small resistor.
- **Core supply:** C10 and C11 (2.2 µF) on VCAP.
- **Boot:** R4 holds BOOT0 low. Hold BOOT while applying power to enter the USB bootloader.
- **Reset:** RESET button with C13 (100 nF).

### Peripheral map

| Function | Peripheral | Pins |
|---|---|---|
| Motors M1–M4 | TIM5 CH1–4 | PA0, PA1, PA2, PA3 |
| Spare PWM 1, 2 | TIM3 CH3, CH4 | PB0, PB1 |
| RGB LED data | TIM1 CH1 | PA8 |
| Buzzer | TIM2 CH1 | PA15 |
| ICM-42688-P | SPI1 | PA5 SCK, PA6 MISO, PA7 MOSI, PA4 CS, PE0/PE1 INT |
| BMI088 | SPI3 | PB3 SCK, PB4 MISO, PB5 MOSI, PD10 accel CS, PD11 gyro CS, PE9/PD12/PE10/PD4 INT1–4 |
| BMP581 | I2C2 | PB10 SCL, PB11 SDA, PE6 INT |
| GPS and compass | USART2, I2C1 | PD5 TX, PD6 RX, PB6 SCL, PB7 SDA |
| Telemetry | UART4 | PB9 TX, PB8 RX, PB14 RTS, PB15 CTS |
| Spare UART | USART1 | PA9 TX, PA10 RX |
| Video transmitter | USART3 | PD8 TX, PD9 RX |
| RC receiver | USART6 | PC6 TX, PC7 RX |
| ESC telemetry | UART7 | PE7 RX |
| Console | UART5 | PB13 TX, PB12 RX |
| CAN | FDCAN1 | PD0 RX, PD1 TX, PD3 silent |
| microSD | SDMMC1, 4-bit | PC8–PC11 D0–D3, PC12 CLK, PD2 CMD, PD7 card detect |
| USB | OTG FS | PA11 D−, PA12 D+ |
| Debug | SWD | PA13 SWDIO, PA14 SWCLK |
| Status LEDs | GPIO | PE3 green, PE4 amber, PE5 red |

All four motors share one timer, so they can all run DShot. The two IMUs are on separate SPI buses, so a fault on one bus does not stop the other sensor.

## Sensors

| Sensor | Bus | Position from mounting centre | Notes |
|---|---|---|---|
| ICM-42688-P (`IMU2`) | SPI1 | 0.3 mm left, 16.3 mm toward the ESC edge | 16 MHz SPI clock |
| BMI088 (`IMU1`) | SPI3 | 1.0 mm left, 14.7 mm toward the USB edge | PS tied low for SPI; accelerometer and gyro have separate chip selects |
| BMP581 (`BMP1`) | I2C2, `0x46` | 17 mm right, 1.6 mm toward the ESC edge | SDO low, CSB high for I²C; 2.2 kΩ pull-ups |

Directions are as seen from the top with the USB edge up. All three sensors are on the top side.

Both IMUs point the same way. With the USB edge up, **+X points right, +Y points to the USB edge and +Z points up**, out of the top side. Both therefore need the same rotation in firmware.

> [!NOTE]
> The names are swapped in firmware. ArduPilot probes the ICM-42688-P first, so its "IMU 1" is `IMU2` in the schematic.

## Interfaces

### Connector pinouts

| Connector | Type | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|---|
| `ESC1` | JST-SH 8 | M4 | M3 | M2 | M1 | Telemetry | Current | GND | **VBAT** |
| `VTX1` | JST-SH 6 | **VBAT** | TX | RX | – | – | GND | | |
| `GPS1` | JST-GH 6 | 5 V | TX | RX | SCL | SDA | GND | | |
| `TELE1` | JST-GH 6 | 5 V | TX | RX | CTS | RTS | GND | | |
| `UART1` | JST-GH 6 | 5 V | TX | RX | – | – | GND | | |
| `CAN1` | JST-GH 4 | 5 V | CANH | CANL | GND | | | | |
| `RC1` | JST-SH 4 | 5 V | TX | RX | GND | | | | |
| `PWM1`, `PWM2` | JST-GH 3 | 5 V | Signal | GND | | | | | |
| `SWD1` | JST-SH 6 | 3.3 V | SWDIO | SWCLK | Console TX | Console RX | GND | | |

TX and RX are named from the flight controller's side. The 5 V pins are on `+5V_PERIPH`.

> [!CAUTION]
> VTX1 pin 1 and ESC1 pin 8 carry **battery voltage**. On VTX1 it is next to a 3.3 V MCU signal. ESC pinouts differ between manufacturers, so check the cable before connecting it.

### Interface notes

- **ESD:** DT1240-04LP arrays protect the signal lines. PESD5V0U1BL diodes protect the 5 V, 3.3 V and VBUS connector pins.
- **CAN:** B2 (TJA1057GTK/3) runs from 5 V with 3.3 V I/O. R37 (120 Ω) is always fitted, so the board must be at one **end** of the bus. D24 protects CANH and CANL.
- **USB-C:** device only, with 5.1 kΩ resistors on CC1 and CC2.
- **microSD:** 47 kΩ pull-ups on data, CMD and card detect. R34 (22 Ω) is in series with the clock.
- **GPS I²C:** 2.2 kΩ pull-ups to `+3V3_BUCK`.

## LEDs and buzzer

- **Status LEDs:** green, amber and red through 270 Ω. They are active high.
- **Rail LEDs:** one each for `+5V_COMB`, `+3V3_BUCK` and `+3V3_CLEAN`.
- **RGB LEDs:** four 1312020030000 in series: D25 → D26 → D28 → D27. B3 shifts the 3.3 V data signal to 5 V.
- **Buzzer:** Q1 switches the low side. D29 absorbs the coil's kickback, and R40 keeps the buzzer off during reset.

## PCB layout

### Stack-up

| Layer | Use | Copper | Dielectric below |
|---|---|---|---|
| L1 (top) | Signals, GND pour | 35 µm | 0.099 mm prepreg, εr 4.1 |
| L2 | Solid GND plane | 15 µm | 1.265 mm core, εr 4.6 |
| L3 | GND pour, power and some signals | 15 µm | 0.099 mm prepreg, εr 4.1 |
| L4 (bottom) | Power pours, signals, GND pour | 35 µm | – |

L1 signals sit 0.1 mm above an unbroken ground plane. L4 signals reference L3, which is **not** solid, so fast signals on L4 need an intact ground area above them.

### Placement

- **Top:** MCU, sensors, CAN transceiver, crystal and most connectors.
- **Bottom:** power supplies, microSD, USB-C, ESC and VTX connectors, buzzer and buttons.
- **U1 is rotated 45°** to shorten the fan-out to all four sides.

### Rules

| Item | Value |
|---|---|
| Track width | 0.15 mm minimum, 0.254 mm preferred |
| Clearance | 0.254 mm general, 0.25 mm battery nets |
| Signal via | 0.45 mm pad, 0.2 mm hole (484 used) |
| Power via | 0.6 mm pad, 0.3 mm hole (13 used) |
| USB pair | 90 Ω differential, 0.138 mm tracks |
| microSD | 50 Ω, 0.155 mm tracks |
| Board edge | 0.5 mm |

A 0.3 mm hole needs at least a 0.5 mm pad. A 0.45 mm pad would leave a ring of only 0.075 mm, below the 0.1 mm rule.

### U2 thermal pad

Pad 21 carries U2's heat into the board. It connects to GND through a grid of small vias inside the footprint. Keep those vias on GND and connected **without** thermal relief.

### Design rule check, 2026-12-14

There are no unrouted nets, shorts or clearance errors. Four violations remain, none of which stops the board from working:

| Violation | Effect |
|---|---|
| SD_D0 is 5.2–7.6 mm longer than D2, D3 and the clock (3 reports, limit 5.08 mm) | About 50 ps of skew, negligible at a 50 MHz SD clock |
| "Q1" text is 0.066 mm from the solder mask at D29 | Cosmetic |

## Firmware

The board definition is in [`Claude outputs/hwdef.dat`](../Claude%20outputs/hwdef.dat), with the bootloader in [`hwdef-bl.dat`](../Claude%20outputs/hwdef-bl.dat). The pin list is in [`pin_map_REV5.md`](../Claude%20outputs/pin_map_REV5.md).

Both match the netlist and compile against ArduPilot 4.8.0-dev (commit `5e0714da7e`). ArduCopter leaves about 180 kB of flash free. Neither has run on hardware.

### Serial ports

| ArduPilot port | Connector | Default use |
|---|---|---|
| `SERIAL0` | USB | MAVLink |
| `SERIAL1` | TELE1 | MAVLink 2 |
| `SERIAL2` | UART1 | None |
| `SERIAL3` | GPS1 | GPS |
| `SERIAL4` | VTX1 | None |
| `SERIAL5` | RC1 | RC input |
| `SERIAL6` | ESC1 | ESC telemetry |
| `SERIAL7` | SWD1 | None |

### Set before the first flight

**IMU rotation.** The file still uses `ROTATION_NONE`, which is wrong with the top side up. Use the same value for both IMUs:

| Edge facing forward | Rotation |
|---|---|
| USB / CAN | `ROTATION_ROLL_180_YAW_90` |
| ESC | `ROTATION_ROLL_180_YAW_270` |
| GPS / TELE | `ROTATION_PITCH_180` |
| UART1 / VTX | `ROTATION_ROLL_180` |

**Other settings:**

| Setting | Value |
|---|---|
| `HAL_BATT_CURR_SCALE` | From the ESC datasheet; 40 is a placeholder |
| `CAN_P1_DRIVER` | `1` to enable CAN |
| `SERVO7_FUNCTION` | `120` for the RGB LEDs, plus NeoPixel in `NTF_LED_TYPES` |

Bidirectional DShot is not configured. All 16 DMA streams are already allocated, so it would need some of them to be shared or freed.

## Open issues

### Before ordering

- [ ] **R15:** leave it unfitted. It is missing from the BOM, but still has a footprint and paste openings. Deleting it from the schematic is safer.
- [ ] **Drill file:** the output folder of 2026-12-14 has Gerbers but no NC drill file. The board cannot be made without one.
- [ ] **U2 part number:** `PLM65645SRZTRQ1` has TI's pre-production prefix. Check that an orderable version exists.
- [ ] **B2 part number:** the BOM lists `TJA1057BT`. The footprint is for the leadless `TJA1057GTK/3`.
- [ ] **R12:** change from 750 Ω to 909 Ω.
- [ ] **PC13:** confirm in the datasheet's pin table that it accepts 3.57 V, or change R9 to 56 kΩ (3.15 V).
- [ ] **IC1 footprint:** pad 12 is connected to EN/UVLO. Check this against TI's land pattern.

### Known limits of REV5

| Limit | Effect | Option for the next revision |
|---|---|---|
| ESC1 supplies the whole board through one contact rated about 1 A | The 4 A fuse does not protect the connector | Separate battery input or a larger connector |
| No reverse-polarity protection | Reversed battery conducts through D4 and should blow F1 | P-channel MOSFET |
| No bulk capacitor at the battery input | More ringing when the battery is plugged in | 100 µF / 63 V, or an RC damper |
| Only about 1.6 µF on `+5V_PERIPH` | The rail dips when a device is plugged in | 22–100 µF after the eFuse |
| No pull-ups on the IMU chip selects | They float while the MCU is in reset | 10 kΩ each to `+3V3_CLEAN` |
| No pull-downs on M1–M4 | ESC inputs are undefined during boot | 10 kΩ each |
| No series resistors on the SPI clocks or motor outputs | More overshoot | 22–47 Ω at the MCU |
| No series resistor on `CURR_SENSE` | Filtering depends on the ESC | 1 kΩ before C15 |
| CAN terminator always fitted | Cannot sit mid-bus | Solder jumper |
| SWD1 has no reset pin | Reset needs the button | NRST test pad |

## Bring-up

Keep propellers off throughout.

1. **Inspect.** Confirm R14 is fitted and R15 is empty. Check the orientation of U2, IC1, both IMUs and D4.
2. **Measure resistance** to GND on `VBAT_6S_PROT`, `+5V_BEC`, `+5V_COMB`, `+3V3_BUCK` and `+3V3_CLEAN`. None should be a short.
3. **Power from USB.** Expect about 5 V on `+5V_COMB` and 3.3 V on both 3.3 V rails. `+5V_PERIPH` should be off.
4. **Power from a bench supply** through ESC1: 12 V with a 200 mA limit. Check `+5V_BEC` and `+5V_PERIPH`, then raise to 25 V.
5. **Flash.** Hold BOOT, connect USB and load `arducopter_with_bl.hex` over DFU.
6. **Check the sensors.** Confirm both IMUs and the barometer are detected. Tilt the board and check that nose-down and roll-right display correctly.
7. **Calibrate** the battery voltage against a multimeter.
8. **Load test** the 5 V supply in steps up to 4 A while watching the temperature of U2 and L1.
9. **Test the interfaces:** GPS, RC, CAN, SD logging, then the motors.
