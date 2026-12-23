# Microcontroller Firmware Guide

Choose your board and firmware below. Each guide covers the hardware, installation tools, and a check you can run on the board.

## Index

| Family | Board | Flash | Installation guide |
| --- | --- | --- | --- |
| ESP8266 | ESP-01 | 1 MiB | [MicroPython on ESP-01](#micropython-on-esp-01) |

## MicroPython on ESP-01

[Hardware](#hardware) · [Tools](#install-the-tools) · [Flash size](#check-the-flash-size) · [Firmware](#download-the-firmware) · [Flashing](#erase-and-flash) · [Verification](#verify-micropython) · [Troubleshooting](#troubleshooting)

The ESP-01 reads GPIO0 at startup. **Power up in PROG to flash, then power up in UART to run MicroPython.** Unplug the programmer before moving the switch and plug it back in afterward.

### Hardware

- An **ESP-01** module with an ESP8266 and 1 MiB of flash.
- A computer with a USB port.
- An **ESP-01 USB-to-serial programmer** with a 2×4 socket, onboard 3.3 V regulator, and PROG/UART switch. A separate USB-to-serial adapter also works with the wiring below.

<img src="images/esp_01_programmer_2.jpg" alt="ESP-01 USB programmer with a yellow 2×4 socket and a black UART/PROG slide switch" width="520">

(Ref: https://www.tech-spy.co.uk/2019/05/esp-01-programmers-compared/)

*On this programmer, slide the switch toward the yellow socket for **PROG** or toward the USB plug for **UART**.*

```text
                   ESP-01 USB programmer         ESP-01 socket
                  ┌───────────────────────────┐
Computer ◄─ USB ─►│ USB-to-serial converter   ├── TX / RX
                  │ 3.3 V regulator           ├── VCC / GND
                  │ UART ◄── switch ──► PROG  ├── GPIO0
                  └───────────────────────────┘
```

With USB disconnected, match the module's GND and VCC pins to the socket markings or the programmer's pinout. Switch positions vary by adapter. Follow the printed labels.

<details>
<summary>Wiring a separate 3.3 V USB-to-serial adapter</summary>

Use jumper wires, pull-up resistors, and a [regulated 3.3 V supply rated for at least 500 mA](https://docs.espressif.com/projects/esp-techpedia/en/latest/esp-friends/get-started/try-firmware/try-firmware-hardware/esp8266.html). Use 3.3 V logic. **Never apply 5 V to the ESP-01's supply or signal pins.**

```text
USB-to-serial adapter                ESP-01
TX  ───────────────────────────────► RX (GPIO3)
RX  ◄─────────────────────────────── TX (GPIO1)
GND ─────────────┬────────────────── GND
Supply GND ──────┘
Supply 3.3 V ─────────────────────── VCC
```

Pull EN (CH_PD), RST, GPIO2, and GPIO0 up to 3.3 V through separate 10 kΩ resistors if the module lacks pull-ups. Leave the adapter's power pin disconnected. For [boot mode selection](https://docs.espressif.com/projects/esptool/en/latest/esp8266/advanced-topics/boot-mode-selection.html), use a jumper in place of the switch.

| Switch equivalent | GPIO0 at power-up | Result |
| --- | --- | --- |
| PROG | Jumper to GND | Serial bootloader |
| UART | Remove jumper so GPIO0 is pulled high | Run the installed firmware |

Disconnect power before changing the jumper. Cycle the external supply whenever the steps below say to reconnect USB.

</details>

### Install the tools

Install [Python 3.10 or newer](https://www.python.org/downloads/) with pip. Open a terminal in your download folder and install [esptool](https://pypi.org/project/esptool/) to write firmware and [mpremote](https://docs.micropython.org/en/latest/reference/mpremote.html) to run Python on the board.

```sh
python -m pip install esptool==5.7.0 mpremote==1.29.0
```

Use `py` on Windows or `python3` on Linux/macOS if that is your Python launcher. Use the same launcher throughout.

### Check the flash size

1. With USB unplugged, seat the ESP-01 in the programmer, set **PROG**, and plug it in.
2. Run the following command. If several ports appear, compare the list before and after connecting the programmer.

   ```sh
   python -m mpremote connect list
   ```

3. Replace `COM3` in every command with your port, such as `COM5` or `/dev/ttyUSB0`. Close any serial monitor and check the chip.

   ```sh
   python -m esptool --chip esp8266 --port COM3 flash-id
   ```

4. Continue only if the detected flash size is **1MB** (1 MiB). If it differs or detection fails, stop before erasing.

### Download the firmware

**[Download MicroPython v1.29.0 for ESP8266 with 1 MiB flash (.bin)](https://micropython.org/resources/firmware/ESP8266_GENERIC-FLASH_1M-20260824-v1.29.0.bin)**

For another release, choose **Firmware (1MiB flash)** on the [official ESP8266 downloads page](https://micropython.org/download/ESP8266_GENERIC/). Look for `ESP8266_GENERIC-FLASH_1M-` in the filename and update the write command accordingly. The standard build requires at least 2 MiB and can leave a 1 MiB module in a boot loop.

### Erase and flash

> [!WARNING]
> Erasing removes the existing firmware, settings, and files. Back up anything you need and confirm the port before continuing.

1. Reconnect the programmer in **PROG** mode to restart the bootloader. Erase the flash and wait for completion.

   ```sh
   python -m esptool --chip esp8266 --port COM3 erase-flash
   ```

2. Unplug and reconnect in **PROG** again. From the folder containing the downloaded file, write it at address `0x0`. Keep [DOUT mode](https://docs.micropython.org/en/latest/esp8266/tutorial/intro.html) for compatibility with ESP-01 flash chips.

   ```sh
   python -m esptool --chip esp8266 --port COM3 --baud 460800 write-flash --flash-mode dout --flash-size 1MB 0x0 ESP8266_GENERIC-FLASH_1M-20260824-v1.29.0.bin
   ```

3. Wait for esptool to verify the data and exit before disconnecting USB.

### Verify MicroPython

1. Unplug the programmer, switch to **UART**, and reconnect it. Allow a few seconds for the first boot.
2. Run this command from your computer.

   ```sh
   python -m mpremote connect COM3 exec "import sys; print(sys.implementation.name, sys.platform)"
   ```

   Expected output is `micropython esp8266`. This confirms the board boots and executes Python.

3. To open the [interactive Python prompt](https://docs.micropython.org/en/latest/esp8266/tutorial/repl.html), run the following command and press **Enter**.

   ```sh
   python -m mpremote connect COM3 repl
   ```

   At `>>>`, type `2 + 2` and press **Enter**. The board should print `4`. Press **Ctrl+]** to exit.

### Troubleshooting

| Symptom | What to check |
| --- | --- |
| No serial port appears | Identify the USB chip. For a CH340 on Windows, install the [WCH driver](https://www.wch-ic.com/downloads/CH341SER_EXE.html) if needed. |
| esptool stays at `Connecting...` | Close mpremote and serial monitors. Reconnect in PROG. With manual wiring, check crossed TX/RX and common ground. |
| Write fails partway through | Reconnect in PROG and retry the write at `--baud 115200`. Check the 3.3 V supply. |
| `flash read err, ets_unpack_flash_code` or repeated resets | Confirm the file contains `FLASH_1M`. Erase and rewrite with `--flash-mode dout` at `0x0`. |
| No Python prompt after a successful write | Power-cycle in UART, recheck the port, then press **Ctrl+C** and **Enter** in the REPL. |

The command syntax was checked with Python 3.14, esptool 5.7.0, and mpremote 1.29.0. Flashing and boot verification have not been tested on physical hardware for this guide.
