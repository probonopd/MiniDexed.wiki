![Case](https://user-images.githubusercontent.com/2480569/169109422-3bea5b13-3a31-4f22-9c05-42ade11cafea.jpg)

# 3d printable file

![image](https://github.com/probonopd/MiniDexed/assets/2480569/f2636cff-f7b8-4b4c-baa1-b31a706721bd)

[STL file for Raspberry Pi 2/3/4 with LCD and rotary encoder](https://github.com/probonopd/MiniDexed/files/9184430/RPi_2_3_4.zip)

![Internals](https://user-images.githubusercontent.com/2480569/169115034-0be57842-79f9-4c41-a8c4-9db9e43f62c1.png)

# Pinout

__Please note:__ MiniDexed can be used without any hardware attached to the Raspberry Pi GPIOs. All hardware is optional and there are a number of different control schemes but this one is a good starting point:
* 16x2 character LCD.
* Rotary encoder.
* DAC for audio output.
* Optional link to a 3V3 compatible MIDI module.

![](https://user-images.githubusercontent.com/2480569/166105580-da11481c-8fc7-4375-8ab1-3031ab5c6ad0.png)

Schematic:

![](https://user-images.githubusercontent.com/68612569/166874870-f8247042-0760-4091-a58d-3a1c9e6b23d0.png)

The schematic assumes a 5V powered LCD module - use 3V3 if you have a 3V3 powered module.

Wiring diagram:

![](https://user-images.githubusercontent.com/68612569/166874875-aeabc99b-99dc-4536-a862-2807381d5a77.png)

GPIO Pin Summary:

| GPIO | Pin | Description |
| --- | --- | ---|
| 2 | 3 | I2C SDA (Optional) |
| 3 | 5 | I2C SCL (Optional) |
| 4 | 7 | LCD RS |
| 9 | 21 | Encoder DT |
| 10 | 19 | Encoder CLK |
| 11 | 23 | Encoder Switch |
| 14 | 8 | TXD - MIDI OUT |
| 15 | 10 | RXD - MIDI IN |
| 17 | 11 | LCD E |
| 18 | 12 | DAC I2S BCK |
| 19 | 35 | DAC I2S LCK |
| 21 | 40 | DAC I2S DIN |
| 22 | 15 | LCD D4 |
| 23 | 16 | LCD D5 |
| 24 | 18 | LCD D6 |
| 25 | 22 | LCD D7 |

The above configuration will largely work with the default minidexed.ini just with the following changes:
```
SoundDevice=i2s
```

To use the I2C version of the displays (although see the notes below about pull-ups and logic voltage leves), requires setting the I2C addresses of the "backpack" as follows:
```
# For 1602 displays
LCDI2CAddress=0x00
# For SSD1306 displays
SSD1306LCDI2CAddress=0x0
```
A switched encoder is enabled by default with click="select"; longpress="back"; double click="home".

# Display

## 16x2 LCD

[LCD1602 display](https://www.berrybase.de/en/sensors-modules/displays/alphanumeric-displays/alphanumerisches-lcd-16x2-gr-252-n/gelb) or similar. Midas MCOB21605C1V-EWP OLED is also known to work. Both "raw" displays and displays with an i2c "backpack" are supported by the software. So you can get a display with or without an i2c "backpack" board. An an i2c "backpack" board greatly simplifies the setup because fewer physical connections need to be made.

An an i2c "backpack" board comes with a built-in potentiometer to adjust contrast. If you are not using An an i2c "backpack" board, you can use a 10k potentiometer between the contrast pin (V0) and GND. The contrast varies with a changing environment temperature. If you don't have a 10k potentiometer at hand, a 2.2k resistor may also do the job, but you may have to experiment with the exact value. If you have a display with an i2c "backpack" PCB, there is already a contrast potentiometer installed.

Note: If you have a common version of the I2C backpack it is probably using either the PCF8574 or PCF8574A expander chip.  The design of this expander usually has the three configurable address pins pulled HIGH which, with no solder bridges in place, would give them a default I2C address of either 0x27 (non-A version) or 0x3F (A version).

**WARNING:** Some backpacks are designed to be powered by 5V and include pull-up resistors on the I2C bus to 5V too. If you have one of these you will need a 3V3 to 5V level shifter to avoid pulling up the Pi's I2C GPIO pins to 5V! Alternatively it may be possible to remove (desolder) the built-in pull-ups. There are some that don't include pullups on the I2C line at all.

If you're not sure what kind you have, power the LCD from 5V and GND only, _without connecting it I2C to the pi_, and measure the voltage on the I2C pins.  If it is 5V there are pull-ups with no built-in level shifting.  If it is 3V3 then there are pull-ups with built-in level shifting. If it reads 0, then there are (probably) no pullups at all.  Some LCDs will work fine with VCC=3V3 and some won't.  If there is no built-in level shifting, try powering from 3V3 and see if it works and the display is visible.

The following shows two modules - one without pull-ups (red-left) and one with pullups (black-right).

![LCM1602](https://github.com/user-attachments/assets/ee0c0696-4334-46a1-8b59-27fe03ee5abc)

The following shows how the pull-ups are connected to the PCF85474 on the black (right) module, and how to remove them.  The Raspberry Pi has pull-ups hard-wired onto I2C ([more here](https://learn.adafruit.com/working-with-i2c-devices/pull-up-resistors) and [here](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html#inputs)) so this should be ok.  But this is considered advanced, and _"use at your own risk"_.  Different LCD boards will have the pull-ups in different positions so it is important to verify how they are connected to the PCF8574 before getting out a soldering iron.

![LCM1602-Pullups](https://github.com/user-attachments/assets/ad109ea8-b1eb-41d9-92d8-4bf28b86f264)

Non-backpack LCDs, whilst still powered by 5V, are only connected to Pi GPIO outputs, so driving them at 3V3 from the Pi should be fine ([more here](https://forum.pjrc.com/index.php?threads/3-3v-character-lcds.24206/)).

Pinout with I2C backpack assuming no level shifting is required (thanks @Banana71):

![](https://user-images.githubusercontent.com/104296205/197457928-df7c8fba-02d6-473b-b433-bdd2e3713bb3.png)

## SSD1306 128x32 and 128x64 i2c OLED

There is also support for SSD1306 128x32 and 128x64 i2c OLEDs. These displays can be used via i2c. Currently there is only text mode supported, but any work that would allow us to show graphical representations of the algorithms would be highly welcome!

**WARNING:** Once again some of these displays assume 5V power and some 3V3, and some can be powered from 5V and still be fine with a 3V3 I2C bus.  As a general rule, the 128x32 (shown left) tend to include a level shifter, meaning they can be powered from 5V but only pull-up I2C to 3V. The 128x64 (shown middle and right) often don't so the I2C bus may be pulled-up to VCC.  The level shifter can usually be spotted on the board if you examine it. The photo on the right shows a 128x64 board that does include the level shifter (marked "U2"), but once again, measure the voltage on the I2C connections prior to connecting to your Pi!

![image](https://user-images.githubusercontent.com/2480569/183244459-15601fde-1e42-4e2f-8208-13a7a69071bc.png)
![image](https://user-images.githubusercontent.com/2480569/183244462-5aa703a7-e1ca-48e0-950f-6738bf38b7bc.png)
![ssd1306-128x64](https://github.com/probonopd/MiniDexed/assets/68612569/5102fb78-0008-4652-a112-3cf10465c660)

## SSD1305 i2c OLED

SSD1305 is a larger variant of SSD1306. In minidexed.ini you can set `SSD1306LCDWidth=132`. For details, please see [here](https://github.com/probonopd/MiniDexed/issues/808).

## SPI ST7789 Displays

There is some support for ST7789 displays.  This is not enabled by default and will need to be configured in minidexed.ini ([details here](https://github.com/probonopd/MiniDexed/wiki/Files#st7789-spi-displays)).

Given the wide range of ST7789 displays available, there is no guarantee that any specific display will be supported, and some bespoke configuration is almost certainly required.  For these reasons, the use of ST7789 displays is considered an _**advanced option**_ for those wishing (and willing) to experiment.

# User Interface controls
## Rotary Encoder

[KY-040 rotary encoder](https://www.berrybase.de/en/components/passive-components/potentiometer/rotary-encoder/drehregler/rotary-encoder-mit-breakoutboard-ohne-gewinde-und-mutter) or similar.

> [!NOTE]  
> In recent versions of MiniDexed (2026-Jan) adding capacitors to the encoder **should be obsolete** due to changes in the code. As there is not yet much experience with omitting the capacitors, the instructions for their installation have not yet been removed.

To improve precision, solder in 2 10nf capacitors: CLK to ground and DT to ground. Some breakout boards may even have empty pads for 0603 size capacitors to be soldered in.

![KY-040 Kondensatoren small](https://user-images.githubusercontent.com/104296205/219660134-614f4633-b2ed-4928-979d-0c96abf0907c.jpg)

Sample picture: KY-040 with two 10nF capacitors

## User Interface buttons

Buttons can be attached to GPIO pins which will be configured for "PULLUP" mode.  This means that any buttons only need to momentarily connect the appropriate GPIO pin to GND to activate the button.

Button configuration options are available for any the following:
* Menu Prev/Next/Select
* Back and Home
* Program change (up/down)
* Bank change (up/down)
* TG select (up/down)

All buttons can optionally also be triggered over MIDI using CC or Note messages.

This provides the following options for user interface controls:
* Display with switched rotary encoder.
* Display with rotary encoder and select/back/home.
* Display with prev/next/select/back/home.
* Program/Bank up/down and TG up/down (for a simple headless system that just requires voice selection).
* Display with MIDI controls for prev/next/select/back/home.
* MIDI controls for headless operation for program and TG up/down.

For more details refer to the explanations of the appropriate configuration settings in [minidexed.ini](https://github.com/probonopd/MiniDexed/wiki/Files#buttons) and the [MIDI implementation](https://github.com/probonopd/MiniDexed/wiki/MIDI-Implementation).

# Audio

The headphone jack on the Raspberry Pi is known to produce very low quality, noisy sound. Hence it is suitable for functional testing at best. For everything else, you need to either use an i2c DAC or HDMI audio.


## I2S DAC

PCM5102A and PCM5122 based DACs are supported.

The [GY PCM5102 DAC module](https://github.com/dwhinham/mt32-pi/wiki/GY-PCM5102-DAC-module) ([schematic](https://todbot.com/blog/2023/05/16/cheap-stereo-line-out-i2s-dac-for-circuitpython-arduino-synths/)) (also its variant HW-823) and the [CJMCU 5102 DAC module](https://github.com/dwhinham/mt32-pi/wiki/CJMCU-5102-DAC-module) seem to be reasonably priced I2S DAC modules.

**Note:** it is common for cheap GY-PCM5102 modules to come with no solder bridges configured.  If you connect it up and there is no sound that is one of the first things to check.  Details of the required jumper settings [can be found here](https://github.com/dwhinham/mt32-pi/wiki/GY-PCM5102-DAC-module).

Once again for any DIY solution, check the IO voltages are compatible with the Pi.  In the case of the GY-PCM5102 modules, they include an on-board power stabiliser to ensure 3V3 operation (and interface) when powered by 5V.

HifiBerry DACs seem to use the same chips but are much higher priced.

The chinese clone PiFi DAC+ v2.0 (PCM5122 based) work fine.

The ES9023 based TeraDak.com board has been reported to work.

UDA1334A based DACs also work.

MAX98357 based Mono DACs with built-in amplifiers also work (but according to [this](https://github.com/probonopd/MiniDexed/issues/309) volume is a bit low).

User reported working and non-working hardware is being discussed [here](https://github.com/probonopd/MiniDexed/discussions/279).

__Please note:__ We don't know whether MiniDexed can work with other DACs. DACs that only use I2S are more likely to work than DACs that use I2S and I2C, which may require an I2C initialization sequence that is different for each DAC model. If you have your I2S+I2C DAC working in Linux, you can make a [dump](https://github.com/rsta2/circle/issues/298) of its registers as a starting point... and then get it ported to the [Circle](https://github.com/rsta2/circle/) environment which MiniDexed is based on.

## HDMI to audio

As an inexpensive, solder-free alternative you can use a HDMI to VGA adapter with audio out.

![Unbenannt](https://user-images.githubusercontent.com/2480569/163554922-de46c194-2692-4035-bf02-219c9fbdd51c.jpg)

For it to work, you need to [simulate a VGA screen](https://www.geeks3d.com/20091230/vga-hack-how-to-make-a-vga-dummy-plug/) being attached by using a resistor, because otherwise the sound will be silent.

![Unbenannt](https://user-images.githubusercontent.com/2480569/163554234-0b4bf0be-c89f-40be-888a-848b203cd53b.jpg)

Tested on a Raspberry Pi 2 and on a Raspberry Pi Zero.

## USB MIDI devices

By default, MiniDexed will act as a USB MIDI host and accept (Audio/MIDIStreaming) class compliant USB MIDI devices connected to it (e.g., MIDI controllers such as keyboards).  If your device isn't recognized, then there are some additional USB options that can be specified in the [cmdline.txt file](https://github.com/probonopd/MiniDexed/wiki/Files#minidexedini) that might help compatibility. In USB host mode (which is the default), MiniDexed cannot be connected to a host computer over USB (e.g., to send MIDI data from the host computer to MiniDexed). But some Raspberry Pi models can be configured to use USB Gadget Mode instead of USB Host mode, which allows MiniDexed to be used as a USB MIDI device instead - i.e. plugged into (and powered from) another USB host such as a PC running a DAW.  For details of how to use MiniDexed in this way, see "USB Gadget Mode" below.

* Note: If you find selecting voices "hangs" with a USB MIDI device plugged in and see "xhciep: Transfer timed out" on the console whenever you change voice or performance then it might be related to the `MIDIAutoVoiceDumpOnPC` option ([details here](https://github.com/probonopd/MiniDexed/wiki/Files#midi)).  If your USB MIDI device isn't expecting to receive data, having this option set could mean MiniDexed is spamming it with SysEx voice data, which it probably won't like!

Alternatively it is possible to build an adaptor that can act as a USB device and generate MIDI to send to MiniDexed.  Possible methods to achieve this are:
* Build an adapter using a Raspberry Pi Pico and the firmware from https://github.com/rsta2/pico/tree/main/midi_adapter, [midi_adapter.uf2.zip](https://github.com/probonopd/MiniDexed/files/8240422/midi_adapter.uf2.zip). This adapter acts as a USB-MIDI device on the computer, and feeds the MIDI data into the serial input (RXD) on the MiniDexed device.
* This is a [CircuitPython based solution](https://diyelectromusic.wordpress.com/2022/04/21/circuitpython-usb-to-serial-midi-router/) for use with any supported boards that can act as USB devices.
* This is a [USB MIDI Device "co-processor" using a Seeed XIAO SAMD](https://diyelectromusic.wordpress.com/2023/04/16/xiao-pi-usb-midi-device-pcb/) that can be plugged directly into a Raspberry Pi.
* It is also possible to use an Arduino, but that may be more complex compared to any of the above ([more here](https://diyelectromusic.wordpress.com/2022/03/22/arduino-and-usb-midi/)).

## USB Gadget Mode

The following Raspberry Pi boards can act as a USB device using "USB Gadget Mode":
* Raspberry Pi 1 A and A+
* Raspberry Pi 3 A+
* Raspberry Pi 4
* Raspberry Pi Zero, Zero W and Zero 2W

As a USB Gadget (device) the Pi can be plugged into a USB host and "just work" as a USB MIDI device with no other connections required other than sound output.  MiniDexed provides a class compliant USB MIDI end point, meaning it should "just work" with any system that supports class compliant USB MIDI.  It does not allow USB audio or access to the SD card.

In USB Gadget mode the Pi will obtain its power from the USB host it is plugged into and it MUST NOT be powered independently.

Also, the Pi cannot be used as a USB gadget (device) and USB host at the same time so it will not support other USB peripherals being plugged in whilst in USB Gadget mode even if the onboard USB ports are not otherwise in use.

To run a Raspberry Pi as a USB device requires the following connections to connect to a USB host (such as a PC):
* Pi A, A+ or 3A+ - use a USB A to USB A lead.  Do NOT use the micro-USB socket for power.
* Pi 4B - use the USB C socket with a USB C to USB C or USB C to USB A lead.  Do NOT use the USB A sockets.
* Pi Zero, Zero W, Zero 2 - use a micro USB to USB A lead or "OTG adaptor" in the "USB" micro USB socket.  Do NOT use the micro USB "PWR IN" socket.

**Important: As stated above, the Pi cannot be powered as a USB device and via independent power at the same time**.  However it is possible that the USB device link might not supply enough power for MiniDexed to run with additional peripherals.  Some users have found inventive ways to solve this problem - there is some discussion here: https://forums.raspberrypi.com/viewtopic.php?t=352564 - but this is NOT recommended for use with MiniDexed unless you already know what you are doing.

USB Gadget (device) mode can be enabled at boot time by setting `USBGadget=1` in MiniDexed.ini.

**Hardware Control of USB Mode**

It is also possible to configure a `USBGadgetPin` when `USBGadget=1` to enable hardware control over the USB mode.  If `USBGadgetPin` is configured to a GPIO number and that corresponding GPIO pin is connected to GND on boot then USB Gadget (device) mode is enabled.  If the configured `USBGadgetPin` is left unconnected (so pulled HIGH) then USB host mode is enabled.  By default, `USBGadgetPin=0` so that the mode is set by `USBGadget` only.

The default is `USBGadget=0`, i.e. run in "normal" USB host mode.  MiniDexed has its own USB vendor and device ID of 0x1209 and 0cF043. This cannot be changed without a rebuild from source.

If USB Gadget mode is enabled on a Pi that doesn't support it, MiniDexed will halt on power up with messages displayed on the HDMI console.

**_Be sure to use the correct USB connection for the chosen USB mode otherwise you could damage your Pi._**

## Classic MIDI input

Thanks to Raspberry Pi builtin serial port, MiniDexed will happily accept Classic MIDI messages. There are a number of options for this.  The following have been shown to work:
* [Clumsy MIDI Interface](https://github.com/gmcn42/clumsyMIDI)
* [MiniDexed Raspberry Pi IO Board](https://diyelectromusic.wordpress.com/2022/07/28/minidexed-raspberry-pi-io-board/)
* _Add other MIDI interface modules here..._

An alternative DIY MIDI IN circuit can be constructed using an optocoupler, diode and resistors.  This is the circuit [recommended](https://diyelectromusic.wordpress.com/2021/02/15/midi-in-for-3-3v-microcontrollers/) by [@diyelectromusic](https://github.com/diyelectromusic) for use with 3V3 logic levels:

![MIDI-IN-3V3-Schematic](https://github.com/probonopd/MiniDexed/assets/68612569/fd18e625-deff-477d-9194-618a1d5c08bd)

Notes:
* This shows 5-pin DIN and TRS sockets, but only one is required.  The TRS is wired for "Type A" (as per the MIDI spec) operation.
* A 1N914 is shown, but really any small signal diode should be fine - e.g. 1N4148.
* A H11L1 Schmitt Trigger Output Optocoupler is recommended (there are other similarly labelled chips that won't work - [more here](https://github.com/probonopd/MiniDexed/discussions/489)).

There is a discussion relating to [DIY MIDI OUT for 3V3 systems here](https://diyelectromusic.wordpress.com/2021/01/23/midi-micropython-and-the-raspberry-pi-pico/).

**Warning**: DO NOT use any of the 5V logic level circuits you'll find on the Internet (e.g. those using the 6N138 at 5V designed for use with an Arduino).  Feeding a 5V RX level from an optocoupler into the Raspberry Pi's RX pin will damage the Pi.

Below is the original circuit described for use with MiniDexed that was apparently successfully tested on a Raspberry Pi 1B+ but that has had reports of possibly not being optimal. Please see [this discussion](https://github.com/probonopd/MiniDexed/discussions/279?notification_referrer_id=NT_kwDOACXZubIzNzc2Mjc4OTg0OjI0ODA1Njk#discussioncomment-3826300).

![classicMidi](https://user-images.githubusercontent.com/191885/165715002-9deffc1c-37e0-4f0e-a279-4e9cb55b7bbb.png)





