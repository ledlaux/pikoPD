# picoPdall Manual

This project brings Pure Data (Pd) to Raspberry Pi Pico boards, providing an easily configurable hardware abstraction layer for building embedded audio and MIDI applications using Pd patches.

Hardware is configured through a simple JSON file, where you define pins, peripherals, and board features. The Python-based build system combines CMake, hvcc compiler, and picotool to automate the entire workflow — from patch conversion and code generation to firmware compilation and flashing the board.

Project supports hvcc-compatible vanilla Pd objects and heavylib objects, such as hv.osc~ and hv.lfo~.


## Table of Contents
- [Toolchain Setup](#toolchain-setup)
- [Architecture](#architecture)
- [Project Configuration](#project-configuration)
  - [Build](#build)
- [Hardware Configuration](#hardware-configuration)
  - [Audio Setup](#audio-setup)
  - [Buttons](#buttons)
  - [ADC](#adc)
  - [DAC](#dac)
  - [LED](#led)
  - [Joystick](#joystick)
  - [Encoder](#encoder)
  - [Sensors](#sensors)
    - [MPR121 – Capacitive Touch](#mpr121--capacitive-touch)
    - [HC-SR04 – Ultrasonic Distance](#hc-sr04--ultrasonic-distance)
    - [CNY70 – Optical](#cny70--optical)
    - [HX710 – Air Pressure](#hx710--air-pressure)
    - [HX711 – Load Cell](#hx711--load-cell)
  - [Display](#display)
- [MIDI](#midi)
- [Polyphonic Input](#polyphonic-input)
- [Sample Loading](#sample-loading)
- [Audio Input and FX](#audio-input-and-fx)
- [Serial Monitor](#serial-monitor) 
- [Web Control and OSC](#web-control-and-osc)
- [Web Config Tool](#web-config-tool)
- [Useful Links](#useful-links)



# Toolchain Setup

## Python 3.10+ 

  - jinja2
  - pyserial

python3 -m pip install -r requirements.txt

## CMake, Ninja and arm-none-eabi-gcc

### Mac:
```bash
brew install cmake
brew install ninja
brew install git  
xcode-select --install  
brew install arm-none-eabi-gcc
```
If you encounter *nosys.specs* error  after installation of the arm-none-eabi-gcc homebrew version:

```bash
brew uninstall --force arm-none-eabi-gcc
brew uninstall --force arm-none-eabi-binutils
brew install gcc-arm-embedded
```

I recommend using the official ARM toolchain.

Download:  
[https://developer.arm.com/downloads/-/a ... -downloads](https://developer.arm.com/downloads/-/arm-gnu-toolchain-downloads)

Then add this to the PATH:
```bash
echo 'export PATH="/Applications/ArmGNUToolchain/14.3.rel1/arm-none-eabi/bin:$PATH"' >> ~/.bash_profile && source ~/.bash_profile
```
### Linux:  
```bash
sudo apt install cmake git python3 build-essential gcc-arm-none-eabi libnewlib-arm-none-eabi libstdc++-arm-none-eabi- newlib ninja
```  

## Heavy compiler (hvcc) 

```bash
python3 -m venv venv
source venv/bin/activate
git clone https://github.com/Wasted-Audio/hvcc.git  
cd hvcc/  
pip3 install -e .  
```

## Raspberry Pi Pico SDK 

```bash
git clone https://github.com/raspberrypi/pico-sdk.git  
cd pico-sdk  
git submodule update --init  
```

Set pico-sdk path environment variable:  
```bash
export PICO_SDK_PATH=/your_path/pico-sdk
```  

## pico-extras 

Must be placed inside the pico-sdk folder.

```bash
cd pico-sdk  
git clone https://github.com/raspberrypi/pico-extras.git  
cd pico-extras  
git submodule update --init  
```

## picotool 

### Mac:  
```bash
brew install picotool
```  

### Linux:  

```bash
git clone https://github.com/raspberrypi/picotool
cd picotool
mkdir build && cd build
cmake .. -DPICO_SDK_PATH=$PICO_SDK_PATH
make -j8
sudo make install
```
# Architecture

Audio processing is separated from hardware control by using both cores of the Raspberry Pi PICO/PICO2:

### Core 0 — Hardware & Control
* Reads buttons, sensors, GPIO, and analog inputs using polling and PIO.
* Handles ADC/CV inputs and MIDI communication.
* Maps hardware controls to Pure Data patch parameters.

### Core 1 — Audio Engine
* Runs the compiled HVCC Pure Data audio code.
* Handles real-time audio generation without interruptions.
* Uses PIO for accurate audio output timing (I2S or high-frequency PWM).
* Provides stable audio performance with low jitter and fewer dropouts.


# Project Configuration

- picoPdall supports hvcc-compatible vanilla Pd objects and heavylib objects, such as hv.osc~ and hv.lfo~.
- Check Pd patch examples in the folder.
- The `[s @hv_param]` and `[r @hv_param]` object names must exactly match (case-sensitive) names defined in the config file.
- The script automatically includes objects present in the patch and ignores unconnected.
- Debug console, when enabled, will also output Pd `[print]` objects. Use it moderately, because it can crash the device.
- If you change board and MIDI mode or encounter compile-time errors remove the project folder or rename it to rebuild files.
- Tested on macOS.

```
workspace/
├── pico-sdk/
│   └── pico-extras/
├── picotool/
├── picoPdall/
│   ├── docs/
│   ├── lib/
│   │   └── heavylib/
│   ├── patches/           # Pd patches folder
│   ├── src/               # hardware config source files
│   ├── templates/
│   │   └── main.cpp       # template 
│   ├── project/
│   │   ├── build/         # build folder (uf2 file here)   
│   │   ├── hvcc/          # hvcc compiler generated files
│   │   ├── src/             
│   │   └── CMakeLists.txt  
│   ├── board.json         # user config file
│   └── picopdall.py          # picoPdall build script

```

## Build

picopdall.py

- Converts Pure Data (`.pd`) patch to C code via **hvcc** compiler
- Copies config files into project folder from `/src`
- Configures hardware using `board.json`
- Uses main.cpp as a project template
- Builds firmware using **CMake** in a `build/` folder  
- Checks for device in BOOTSEL mode
- Flashes UF2 firmware to PICO board and restarts device

Enter bootloader mode by holding device boot button

```
python3 picopdall.py patches/heavy.pd project_name 

optional arguments:
  -h, --help           Show help message and exit
  -b, --board          Path to custom json configuration file
  -f, --flash          Flash UF2 to Pico (BOOTSEL mode required)
  -c, --clean          Clean the project folder and recompile
  -s, --serial         Open serial console after reboot
  -x, --skip-hvcc      Disable hvcc file regeneration for manual editing
  -v, --verbose        Enable verbose compiler console debug output
```

# Hardware Configuration

Hardware configuration is done by adjusting the `board.json` file.  
This file defines how the board hardware (LEDs, inputs, joystick, etc.) is mapped to GPIO pins and how it behaves.

Set in `board.json`:
  
    - board (pico, pico_w, zero, pico2, pico2_w)
    - core frequency 
    - flash size (2, 4, 8, 16, 32)
    - sample rate
    - audio mode (I2S, PWM) and pins
    - voice count
    - led (pwm, rgb and mode)
    - adc pins (knob, cv_in)
    - dac (cv out, pitch)
    - rotary encoder 
    - gate in/out (gate or trigger)
    - button (bang, toggle, switch, touch)
    - joystick and range (regular or midi 1-127)
    - midi mode (uart, usb, host)
      - uart (pins tx 0, rx 1 )
    - debug console
    - sensors
      - cny70 
      - mpr121
      - hc-sr04
      - hx710
      - hx711
    - display
    - web & OSC 
    - masterfx (delay, reverb, limiter)


## Audio Setup

- I2S (PCM5102)
  
```json
  "audio_mode": "I2S",
  "sample_rate": 48000,
  "channel": 2,
  "buffer_size": 64,
  "i2s_data_pin": 9,
  "i2s_bclk_pin": 10
```
LRCK pin is asigned automatically as next after the BCLK.

- PWM 
  
```json
  "audio_mode": "PWM",
  "sample_rate": 48000,
  "buffer_size": 64,
  "pwm_pin": 10
```

## Buttons

```json
"buttons": [
  { "name": "btn1", "pin": 23, "mode": "toggle" },
  { "name": "btn2", "pin": 11, "mode": "switch" },
  { "name": "btn3", "pin": 14, "mode": "bang" }
  { "name": "btn4", "pin": 15, "mode": "touch" }
]
```

TOGGLE:	Latch (On/Off)   
SWITCH:	Press & Release (Momentary)  
BANG:	Trigger, Sends 1.0, then 0.0 after 50ms (can be adjusted)  
TOUCH: capacitive gpio pin sends a Pd bang when touched and a 0 when released. Special case which requires 1 MΩ resistor: 


              GP15
                |
                +---------------- Electrode
                |
                |
              [ 1 MΩ ]
                |
                |
               GND

## ADC 

```json
"adc_pins": [
  { "name": "knob", "pin": 26, "type": "knob" },
  { "name": "cv1", "pin": 27, "type": "cv_in" }
]
```

| Type    | Description                                             |
| ------- | ------------------------------------------------------- |
| `knob`  | Analog control such as a potentiometer (smoothed) |
| `cv_in` | Control voltage input for external analog signals (0–3.3V)       |

! Raspberry Pico can't sample audio so Pd `[adc]` object will not work without an external adc. Check [Audio Input and FX](#audio-input-and-fx) section.


## DAC 

Supports two external 12-bit DACs:

- **MCP4725** – Single-channel I2C DAC.
- **MCP4822** – Dual-channel SPI DAC.

### MCP4725 (I2C)

Configure MCP4725 devices in `board.json`:

```json
{
  "outputs": {
    "mcp4725": [
      {
        "name": "cv_out",
        "sda_pin": 6,
        "scl_pin": 7,
        "mode": "cv"
      },
      {
        "name": "note_out",
        "sda_pin": 6,
        "scl_pin": 7,
        "mode": "note"
      }
    ]
  }
}
```

**Output modes:**

| Mode | Description |
|---|---|
| `cv` | Normalized input from `0.0` to `1.0`, mapped to the full DAC range. |
| `note` | MIDI notes `36–96` (C2–C7), mapped linearly to the full DAC range. |

### MCP4822 (SPI)

The MCP4822 provides two independently configurable channels. Multiple devices can share SCK and MOSI, each requiring a separate CS pin.

```json
{
  "outputs": {
    "mcp4822": [
      {
        "name": "dac1",
        "sck_pin": 18,
        "mosi_pin": 19,
        "cs_pin": 17,
        "channel_a": {
          "name": "pitch_out",
          "mode": "note"
        },
        "channel_b": {
          "name": "cv_out",
          "mode": "cv"
        }
      }
    ]
  }
}
```

**Output modes (configurable per channel):**

| Mode | Description |
|---|---|
| `cv` | Normalized input from `0.0` to `1.0`, mapped to the full DAC range. |
| `note` | MIDI notes `36–96` (C2–C7), mapped linearly to the full DAC range. |
| `raw` | Direct 12-bit DAC value from `0` to `4095`. |

**NOTE mode:** Both DACs use the same linear mapping: C2 = minimum, C7 = maximum. Each octave represents 20% of the output range. This is not yet calibrated for precise 1 V/octave output.

**Voltage range:** The MCP4725 output depends on its supply voltage. The MCP4822 uses its internal 2.048 V reference with 1× gain, giving approximately 2.048 V maximum output.

### Pure Data Usage

Use `[s name @hv_param]` with the names defined in `board.json`, for example:

```text
[s cv_out @hv_param]
[s note_out @hv_param]
[s pitch_out @hv_param]
```


## LED 

Supports 4 LED modes.

- **pd** – Maps a Pure Data `[send]` object directly to the LED.
- **status** – LED turns on when the board is powered and working correctly.
- **midi** – LED blinks in response to incoming MIDI messages.
- **clock** – LED blinks in response to incoming MIDI clock (send START/STOP midi)

```json
"leds": [
  { "name": "led1", "pin": 25, "mode": "pd" },
  { "name": "status", "pin": 24, "mode": "status" },
  { "name": "clock", "pin": 23, "mode": "clock" },
  { "name": "ledRGB", "pin": 16, "is_rgb": true, "mode": "midi" }
]
```

**Builtin LED pins**
| Board     | Pin | Notes                             |
| --------- | --- | --------------------------------- |
| Pico      | 25  | Single-color LED                  |
| Pico W    | 25  | Single-color LED (Cyw43)          |
| Pico Zero | 16  | RGB NeoPixel LED (`is_rgb: true`) |
| Pico 2    | 25  | Single-color LED                  |
| Pico 2w   | 25  | Single-color LED (Cyw43)          |


Code supports up to 12 different led connection.

**RGB led** in Pd patch accepts 1 value (intensity) or 2 values (hue and intensity) in range f0.0-1.0.  
Use `[pack f f]` object before `[s ledRGB]` to send 2 values. 


## Joystick 

Supports 2 joystick connection (each uses 2 adc pins), which can output values in either **regular** or **MIDI 1–127** range.


```json
"joystick": [
  { "name": "joy", "joy_x": 26, "joy_y": 27, "midi_range": true }
]
```

## Encoder

Supports 4 incremental rotary encoders. 

```json
"encoders": [
      { "name": "enc", "pin_a": 5, "pin_b": 6 }
]
```

Use this construct in your patch from [encoder.pd](https://github.com/ledlaux/picoPdall/blob/main/patches/encoder.pd):

- `[r enc @hv_param]` receives incremental encoder changes -1 / +1   
- The value is accumulated using `[f]` and `[+]`
- `[mod]` wraps the value into a fixed range 
- Adjust `mod` to set the number of encoder steps (e.g., `mod 8`, `mod 16`)

## Sensors

### MPR121 – Capacitive Touch 

```json
"sensors": {
      "mpr121": [
        { "name": "mpr1", "i2c_bus": "i2c0", "sda": 4, "scl": 5, "irq": 6, "addr_index": 0 },
        { "name": "mpr2", "i2c_bus": "i2c1", "sda": 6, "scl": 7, "irq": 8, "addr_index": 0 }
      ]
    }
```
Supports up to 4 MPR121 capacitive touch sensor devices on each of the i2c buses. To use two or more MPR121 on the same i2c bus you will have to physically change it's adress and set *addr_index*: 

1. 0x5A,
2. 0x5B,
3. 0x5C,
4. 0x5D

IRQ pin is used by default to make processing more efficient. 

To use this sensor in the Pd  patch create `[r pad1 @hv_param]` object for each pad in numerical order. Script will automatically asign pad objects to each of the devices (0-12, 13-24...) set in *board.json*. 


### HC-SR04 – Ultrasonic Distance 

```json
  "sensors": {
       "hc-sr04": [
        { "name": "distance", "trigger": 2, "echo": 3}
      ]
    }
 ```

Supports multiple HC-SR04 ultrasonic distance sensors. Use object `[r distance @hv_param]`.


### CNY70 – Optical 


```json
"sensors": {
      "cny70": [
        { "name": "cny", "adc_pin": 28 }
      ]
    }
```
The CNY70 is a short-range reflective optical sensor (often called an optoisolator or phototransistor). 

Sensor contains two main parts inside its square plastic housing:

- Infrared (IR) Emitter – An LED that continuously emits invisible infrared light
- Phototransistor (Receiver) – A light-sensitive component that detects reflected IR light
  
When you place a finger or an object in front of the sensor (within a few millimeters), the IR light reflects off the object and hits the receiver. The sensor then outputs a voltage based on how much light is reflected. 

Because there are multiple manufacturers of these sensors, the pin layouts and wiring can differ. Refer to this 3.3V common wiring [scheme](https://app.cirkitdesigner.com/project/fa619fa3-0145-456f-aaa3-b2f01b14e3e7) for Raspberry Pi Pico boards. Note that because infrared light is invisible to the human eye, you will need to look at the LED through a smartphone camera lens to verify that it is turned on and glowing.

To use this sensor in a Pd patch, connect its output to an ADC pin and add `[r cny @hv_param]` object.

### HX710 – Air Pressure 

```json
"sensors": {
      "hx710": [
        {
          "name": "air",
          "sck_pin": 2,
          "dout_pin": 3,
          "release": "0.5",
          "mode": "midi"
        }
      ]
    }
```

The HX710 is a 24-bit analog-to-digital converter commonly used with air pressure sensors.

Mode Selection: supports raw, float (0-1.0) and midi (0-127) mapping options.

Manual calibration in raw mode: adjust values of min_raw and max_raw in /src/sensors/hx710.h. 

Supports adjustable release setting in midi mode.

### HX711 – Load Cell

```json
"sensors": {   
    "hx711": [
    {
      "name": "loadcell",
      "sck_pin": 2,
      "dout_pin": 3,
      "mode": "midi" 
    }
  ]
}
```

Output modes:  raw, float (0-1.0), midi (0-127)
            
To make calibration set RAW mode and then adjust min_raw/max_raw values in /src/sensors/hx711.h.

Connect the standard four-wire output of your load cell to the input terminals of the HX711 module as detailed in the table below:

| Load Cell Wire Color | HX711 Terminal |
| --- | --- |
| Red | E+ |
| Black | E- |
| White | A- |
| Green | A+ |

Wire colours can vary between load cells. Always check your load cell's datasheet before connecting.


## Display

```json
  "display": {
      "enabled": true,
      "driver": "ssd1306",
      "i2c_bus": "i2c0",
      "sda": 4,
      "scl": 5,
      "width": 128,
      "height": 64,
      "mode": "console"
    },
```

Supports SSD1306 display. There are 2 modes which can be set in `board.json`:

1. console - outputs adjusted parameter [print] object float value.
2. pd - outputs 4 [s screen @hv_param] object float values as 2x2 dashboard. Add index 1-4 to the object name.

# MIDI 

```json
"midi_mode": "usb"     // Usb midi device "picoPdall"
"midi_mode": "uart"    // Default pins tx 0, rx 1 
"midi_mode": "host"    // Use otg cable to power pico and usb midi device
```
Standard Pd midi objects such as [notein], [noteout], [ctlin], [ctlout] and [midiout] can be used in Pd patches.
Midi clock and start/stop messages also work with Pd `[midirealtimein]` object.

| CC Number | Parameter               |
|----------:|-------------------------|
| 7         | Master Volume           |
| 8         | Limiter Bypass          |
| 90        | Delay Time              |
| 91        | Delay Send Level        |
| 92        | Delay Feedback Amount   |
| 93        | Delay Bypass            |
| 94        | Reverb Mix              |
| 95        | Reverb Room Size        |
| 96        | Reverb Damping          |
| 97        | Reverb Width            |
| 98        | Reverb Pre-delay        |
| 99        | Reverb Bypass           |
| 120       | Debug Toggle            |

You can enable the masterFX in the board.json. To use safe volume it is recomended to keep limiter on. 

# Polyphonic Input

The Pure Data `[poly]` object works with `[notein]` on PICO, but it is resource-intensive.      

To make MIDI note processing lightweight, a custom voice allocation system with oldest voice stealing was implemented using `[r NOTE]` objects.  

To use the custom system:  
1. Set **voice count** to 2 or more in `board.json`.  
2. Add `[NOTE1, [NOTE2]...` objects for each voice.
4. Use `[unpack]` to extract **note**, **velocity**, and **channel** in the Pd patch.  

Check example in the patch folder. 

# Sample Loading

Sample loading works despite the limitations. Here is a [tutorial](https://www.youtube.com/watch?v=0qgkYWsYdTo) for a sample loading using Plugdata.

By design, hvcc-generated code stores samples in float arrays in RAM, so patch is applied to store them in the flash memory, making it possible to load more.

## Audio Input and FX

Raspberry Pico can't sample audio with builtin analog to digital converters, so Pd `[adc]` object will not work without an external hardware.   

Some successful audio input test example using **PCM1802** (**PCM1808** also should work) and Pd can be found in the [experimental](https://github.com/ledlaux/picoPdall/tree/develop/experimental/audio_input/pcm1802) folder. 

This is not yet fully integrated in the main project and needs separate project build because of the tricky pio and dma settings. Hope to integrate it fully in the future updates, because it is the most requested feature.

Don't expect these devices to run large reverbs, though. RAM is very limited. But if I get my hands on a Pico 2 board equipped with PSRAM, I'll definitely look into how to integrate it and improve these features.

For now, I've added **Delay** and **Reverb** processing as Master FX, which can be enabled in the configuration. Control them with Midi CC.

Keep the **Master Limiter** enabled, and don't forget to use `[clip~ -1 1]` in your Pure Data patch before `[dac~]` to keep audio levels safe. This clipping is already handled in the code, but we're here to learn Pure Data, so use this in your patches too!

# Serial Monitor 

```json
  "console": true
```
Debug console will also output Pd [print] objects, which are parsed automatically. Use it moderately, because it can [crash](https://github.com/ledlaux/picoPdall/issues/25) app with rapid messages from midi knob CC. It happens on RP2350 but not on RP2040.   

If the WEB mode is ON [print] objects are disabled to see regular Pico serial console prints for debugging WiFi connection (need to find a better solution). 

# WEB Control and OSC

Works on pico_w and should work on pico_2w (not tested yet).

```json
 "web": {
    "enabled": true,
    "active_mode": 0,
    "ap": {
      "mode_id": 0,
      "ssid": "picoPdall",
      "password": "12345678"
    },
    "sta": {
      "mode_id": 1,
      "ssid": "",
      "password": ""
    },
    "mdns_name": "picopdall",
    "http_port": 80,
    "osc_enabled": false,
    "osc_port": 8000
  }
```
These are very experimental features. Some examples: https://github.com/ledlaux/picoPdall/discussions/12.

See `patches/web.pd`

## Web
- To receive values from WEB ui /cgi_handler use Pd objects with keyword WEB - [r web @hv_param]  

At this test stage only one slider is enabled in WEB UI which sends values to web1 object inside Pd.   

After device connects to wifi open picopdall.local in the browser. 

For creating custom WEB UI use the library `/lib/pico-w-webserver`. Edit `index.shtml` and than run `makefsdata.py`.   
After that put generated `htmldata.c` inside `/src/web` and rebuild. 

## OSC
- To receive OSC messages on port 8000 use Pd objects with keyword OSC - [r osc @hv_param]  
- To send messages from the picoPdall device on port 8001 use [s osc @hv_param]

Parameter and Event names may only contain alphanumeric characters or underscore (r osc1 @hv_param not /ch/osc1).

To test OSC use the Pd patch `oscNetsendReceive.pd` in /tools.

# WEB Config Tool

I started to develop interactive hardware config tool for this project which is available online:
https://ledlaux.github.io/picoPdall/

You can upload your .pd patch and configuration tool helps map controls to the corresponding patch receivers and senders. 
Click a pin on the board and add a component, or drag a Pd object tag directly onto a pin to asign.
Some of the hardware objects like enc (encoder) are automatically recognized and placed in the inputs category.     
Finaly export the board.json and place it in the picoPdall folder.      

This tool still needs further development, and unfortunately I don't have the time or capacity to work on it right now. 
In the future, it could evolve into a hub for sharing custom user firmwares and a playful educational tool for exploring and interacting with picoPdall projects.

# Useful Links

- About hvcc compiler  
  https://wasted-audio.github.io/hvcc/
- Hvcc supported Pd objects  
  https://github.com/Wasted-Audio/hvcc/blob/develop/docs/reference/objects/supported.md
