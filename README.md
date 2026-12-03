# STM32F446RE Communication Lab – UART | SPI | I²C

Application-based in-class activities (Inclass-Activity-20/11/2026) – **Elevium Industry Readiness Program**

| | |
|---|---|
| **Name** | Suryaa Aryan |
| **USN / Section** | _1BY25EC156 / ECE-2_ |
| **Controller** | STM32F446RE Nucleo-64 (ARM Cortex-M4) |
| **Tools** | STM32CubeIDE (HAL), Proteus VSM |
| **Demo video** | _<paste video link>_ |
| **Full report** | [`docs/STM32F446RE_Communication_Lab_Report.docx`](docs/STM32F446RE_Communication_Lab_Report.docx) |

## Objective
Design, implement and simulate three industry-style mini-projects on the STM32F446RE using the HAL library, and compare the UART, SPI and I²C serial protocols.
Scenario: a manufacturing plant needs a low-cost controller that talks to a PC, logs production data and shows real-time status.

| Activity | Protocol / Device | Use case |
|---|---|---|
| 1 | UART / Virtual Terminal | PC-based production line monitoring and command control |
| 2 | SPI / W25Q32 Flash | Process data logger with read-back verification |
| 3 | I²C / 16×2 LCD (PCF8574) | Real-time monitoring display |

## Pin mapping

| Peripheral | Signal | Pin | Remarks |
|---|---|---|---|
| USART1 | TX / RX | PA9 / PA10 | AF7, 115200 8N1, Virtual Terminal (TX→RXD, RX→TXD) |
| GPIO | Status LED | PA5 | Output; same pin as SPI1_SCK, so used only in the UART project |
| SPI1 | SCK / MISO / MOSI | PA5 / PA6 / PA7 | AF5, full-duplex master |
| GPIO | Flash CS | PA4 | Software output, idle high |
| I2C1 | SCL / SDA | PB6 / PB7 | AF4, open-drain, 4.7 kΩ pull-ups |

---

## Activity 1 – UART communication
STM32F446RE sends machine data (counter, temperature, status) to a PC terminal and accepts the commands **S** (START), **T** (STOP) and **R** (RESET).

**CubeIDE configuration:** USART1 async, 115200 baud, 8 data bits, no parity, 1 stop bit; PA5 = GPIO_Output (LED).

![UART circuit](docs/images/uart_circuit.png)

Code: [`src/activity1_uart_main_user_code.c`](src/activity1_uart_main_user_code.c)

**Output (Virtual Terminal)**

![UART terminal](docs/images/uart_term.png)

| Command | Machine state | Terminal response | LED (PA5) |
|---|---|---|---|
| S | Running | START, RUNNING, periodic data | ON |
| T | Stopped | STOP, STOPPED | OFF |
| R | Count cleared | RESET, Count = 0 | Unchanged |

**Waveform analysis:** at 115200 baud one bit = 1/115200 = 8.68 µs, so a 10-bit frame (1 start + 8 data + 1 stop) = 86.8 µs. The command `S` (0x53 = 01010011b) is sent LSB first: idle high, start 0, data 1,1,0,0,1,0,1,0, stop 1.

![UART frame](docs/images/uart_wave.png)

---

## Activity 2 – SPI communication (W25Q32 Flash data logger)
Logs RPM, temperature and event count into the external SPI Flash and reads them back for verification.

**CubeIDE configuration:** SPI1 full-duplex master, 8-bit, MSB first, CPOL low / CPHA 1st edge (Mode 0), about 4 MHz, software NSS with PA4 as CS (initial High); USART1 as in Activity 1.

| Command | Opcode | Purpose |
|---|---|---|
| Write Enable | 0x06 | Must precede erase / program |
| Read Status Reg-1 | 0x05 | Bit 0 (BUSY) polled until cleared |
| Sector Erase (4 KB) | 0x20 | Erase before programming |
| Page Program | 0x02 | Write up to 256 bytes within one page |
| Read Data | 0x03 | Read bytes from a 24-bit address |
| JEDEC ID | 0x9F | Returns EF 40 16 for W25Q32 |

![SPI circuit](docs/images/spi_circuit.png)

Code: [`src/activity2_spi_main_user_code.c`](src/activity2_spi_main_user_code.c)

**Output**

![SPI terminal](docs/images/spi_term.png)

| Parameter | Written | Read back | Match |
|---|---|---|---|
| RPM | 1450 | 1450 | Yes |
| Temperature | 42.8 °C | 42.8 °C | Yes |
| Event count | 256 | 256 | Yes |

**Waveform analysis:** at about 4 MHz one SCK period is about 250 ns. /CS falls before the first clock and rises after the last byte. In Mode 0, SCK idles low and data is sampled on the rising edge. In Read Data, opcode 0x03 and the 24-bit address go out on MOSI, then data bytes return on MISO while the master sends dummy clocks.

![SPI waveform](docs/images/spi_wave.png)

---

## Activity 3 – I²C communication (16×2 LCD)
Shows live machine parameters (RPM, temperature) on a 16×2 LCD through a PCF8574 I²C backpack and refreshes every second.

**CubeIDE configuration:** I2C1 (PB6 SCL, PB7 SDA), 100 kHz standard mode, 7-bit addressing; PCF8574 at 0x27 (0x4E on the bus as write address). PCF8574 pins: P0=RS, P1=RW, P2=EN, P3=backlight, P4–P7=D4–D7.

![I2C circuit](docs/images/i2c_circuit.png)

Code: [`src/activity3_i2c_main_user_code.c`](src/activity3_i2c_main_user_code.c)

**Output**

![LCD](docs/images/lcd.png)

| Parameter | Line | Displayed | Update period |
|---|---|---|---|
| RPM | 1 | 1450 | 1 s |
| Temperature | 2 | 42.8 °C | 1 s |
| I²C address | – | 0x27 (0x4E write) | – |

**Waveform analysis:** at 100 kHz one SCL period = 10 µs. START (SDA falls while SCL high) → address byte 0x4E → slave ACK on the 9th clock → data → ACK → STOP (SDA rises while SCL high). One byte plus ACK = 9 clocks = 90 µs.

![I2C waveform](docs/images/i2c_wave.png)

---

## Protocol comparison

| Feature | UART | SPI | I²C |
|---|---|---|---|
| Type | Asynchronous | Synchronous | Synchronous |
| Data lines | TX, RX | MOSI, MISO, SCK, CS | SDA, SCL |
| Clock | None (agreed baud rate) | SCK from master | SCL from master |
| Speed | Moderate (≤ 1 Mbps typical) | High (> 10 Mbps) | Moderate (100 kHz – 1 MHz) |
| Device selection | Point-to-point | Chip Select per slave | 7/10-bit address |
| Typical use | PC interface, debug, HMI | Flash, ADC, displays | LCD, sensors, RTC, EEPROM |

UART needs the fewest assumptions but both ends must agree on baud rate and it links only two devices. SPI gave the fastest, full-duplex transfers at the cost of one CS line per slave. I²C needs only two wires for many devices, but its open-drain lines need pull-ups and it is slower than SPI.

## Real-world applications
- **UART** – industrial machine monitoring, PC/HMI command interface
- **SPI** – production data logging to external Flash, fast ADC/sensor interfacing
- **I²C** – operator display, sensors, RTC and EEPROM on a shared bus

## Conclusion
Three communication mini-projects were designed on the STM32F446RE using HAL and simulated in Proteus: a UART command-and-monitor system, an SPI Flash data logger with read-back verification, and an I²C 16×2 LCD status display. Each protocol was configured, tested and its signals analysed.

## How to run
1. Create an STM32CubeIDE project for **STM32F446RE** (Nucleo-64) and configure peripherals as listed above (one project per activity).
2. Paste the matching file from `src/` into the `USER CODE` sections of `Core/Src/main.c`.
3. Build to get the `.hex`/`.elf`, then load it into the STM32F446RE in Proteus VSM and run the simulation.
4. Open the Virtual Terminal (115200 8N1) or LCD to see the output.

## Repository structure
```
STM32F446RE-Communication-Lab/
├── README.md
├── src/
│   ├── UART_main.c
│   ├── UART_Lab.ioc
│   ├── SPI_main.c
│   ├── SPI_Lab.ioc
│   ├── I2C_main.c
│   ├── I2C_Lab.ioc
│   ├── activity1_uart_main_user_code.c.pdf
│   ├── activity2_spi_main_user_code.c.pdf
│   └── activity3_i2c_main_user_code.c.pdf
└── docs/
    ├── STM32F446RE_Communication_Lab_Report.docx
    └── images/
```
