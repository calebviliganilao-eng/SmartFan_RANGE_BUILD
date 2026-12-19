# A Voice-Controlled Smart Fan — ESP32, AWS IoT Core & Amazon Alexa

Convert an ordinary 3-speed mechanical fan into a smart, voice-controlled IoT appliance using an **ESP32**, **AWS IoT Core**, **AWS Lambda**, and an **Amazon Alexa Smart Home Skill**. Control the fan speed using either its physical buttons or Alexa voice commands, with bi-directional state synchronization via AWS IoT Device Shadows.

> For detailed cloud architecture, AWS CLI setup, Lambda logic, firmware APIs, and test cases, see [Documentation](docs/DOCUMENTATION.md).

---

## Features

- **Manual Button Control:** Four buttons control the fan speed (`OFF`, `Low / 33%`, `Normal / 66%`, `High / 100%`).
- **Alexa Voice Control:** Uses the `Alexa.PowerLevelController` interface so you can say *"Alexa, set the smart fan to 50%"* or *"Alexa, increase the smart fan by 10%"*.
- **Cloud State Synchronization:** Uses an AWS IoT Core **Thing Shadow** so physical button presses update the cloud and voice commands update the physical relays.
- **Safety & Level Shifting:** Uses a `TXS0108E` 3.3V-to-5V logic level converter to safely drive a 3-channel 5V relay module from the ESP32.

---

## Hardware Requirements

### Breadboard Prototype
- **1× ESP32 DevKit** (`az-delivery-devkit-v4`)
- **4× Tactile buttons** and jumper wires
- **1× 3-channel (or 3× 1-channel) 5V Relay Module** (5V DC input to drive 230V AC output)
- **1× Logic Level Converter** (3.3V to 5V, e.g., AZ-Delivery `TXS0108E`)
- **1× 5V Power Supply** (e.g., ELEGOO breadboard power supply module)

### Final Fan Build (Optional)
- **1× 3-Speed Desk Fan** (e.g., Daewoo 12-inch table fan)
- **1× Mini AC-to-DC Power Supply** (e.g., AZ-Delivery 220V to 5V module)
- Universal PCB, wires, headers, and soldering equipment

> **⚠️ High-Voltage Safety Warning:** Assembling the final build requires working with mains voltage (220V/230V AC). Take all necessary precautions and consider adding RC snubbers (e.g., Okaya XE1201) across the relays to protect against inductive kickback from the fan motor.

### Pin Wiring

| Component | Function | ESP32 GPIO |
| :--- | :--- | :--- |
| Button 0 (`APP_BTN0`) | OFF (`0%`) | `GPIO19` |
| Button 1 (`APP_BTN1`) | Low Speed (`33%`) | `GPIO18` |
| Button 2 (`APP_BTN2`) | Normal Speed (`66%`) | `GPIO5` |
| Button 3 (`APP_BTN3`) | High Speed (`100%`) | `GPIO17` |
| Logic Converter (`APP_OE`) | Output Enable (`OE`) | `GPIO27` |
| Relay 1 (`APP_RELAY1`) | Low Speed (`33%`) | `GPIO32` |
| Relay 2 (`APP_RELAY2`) | Normal Speed (`66%`) | `GPIO33` |
| Relay 3 (`APP_RELAY3`) | High Speed (`100%`) | `GPIO25` |

---

## Repository Structure

```text
.
├── README.md
├── docs/
│   └── DOCUMENTATION.md
├── aws/
│   ├── lambda_function.py
│   ├── fan1_responses.py
│   ├── lambda_trust_policy.json
│   ├── lambda_permissions.json
│   └── myhome_fan1_policy.json
├── lib/
│   ├── aws/
│   │   ├── app_aws.c
│   │   └── app_aws.h
│   ├── hw/
│   │   ├── app_hw.c
│   │   └── app_hw.h
│   └── wifi/
│       ├── app_wifi.c
│       └── app_wifi.h
├── src/
│   ├── CMakeLists.txt
│   └── main.c
├── platformio.ini
├── sdkconfig
└── tmp/                      # Git-ignored! Store AWS certs/keys here locally
    ├── AmazonRootCA1.pem
    ├── certificate.pem.crt
    ├── private.pem.key
    └── public.pem.key
```

---

## Quick Start

### 1. Cloud Setup (AWS & Alexa)
1. Create an Alexa Smart Home skill named **`myhome_smartfan`** in the [Alexa Developer Console](https://developer.amazon.com/alexa/console/ask).
2. Create an IAM role (`smartfan_lambda_role`), policy (`smartfan_lambda_policy`), and Lambda function (`smartfan_handler` / `smartfan_lambda`) using the AWS CLI.
3. Add the Alexa Smart Home skill ID as the Lambda trigger and paste the Lambda ARN as the skill's **Default endpoint**.
4. Configure **Account Linking** in the Alexa console using your Login with Amazon security profile, then enable `myhome_smartfan` at [alexa.amazon.com](https://alexa.amazon.com/).
5. Create an AWS IoT Core Thing named **`myhome_fan1`**, attach its policy, and download the device certificates and `AmazonRootCA1.pem`.
6. Deploy `lambda_function.py` and `fan1_responses.py`, then run **Discover Devices** in Alexa.

*(See [docs/DOCUMENTATION.md](docs/DOCUMENTATION.md) for the exact AWS CLI commands and JSON policies.)*

### 2. Firmware Setup (PlatformIO)
1. Place your AWS Thing certificates and `AmazonRootCA1.pem` into the `tmp/` folder at the project root (do **not** commit `tmp/` to GitHub).
2. Ensure external libraries from [Packt ESP32 IoT Repository](https://github.com/PacktPublishing/Internet-of-Things-with-ESP32/tree/main/common) are located at `../../common/esp-idf-lib/components`.
3. Activate PlatformIO and export your environment variables:
   
```bash
   source ~/.platformio/penv/bin/activate
   aws iot describe-endpoint --endpoint-type iot:Data-ATS

   export AWS_ENDPOINT='"<your_endpoint>"'
   export WIFI_SSID='"<your_ssid>"'
   export WIFI_PASS='"<your_password>"'
   
```
4. Build, flash, and monitor:
   
```bash
   pio run -t upload && pio device monitor
   
```

---

## Testing

1. **Physical High Speed:** Press button on `GPIO17` → Relay 3 turns **ON** and AWS Thing Shadow updates `powerlevel` to `100`.
2. **Physical OFF:** Press button on `GPIO19` → All relays turn **OFF** and AWS Thing Shadow updates `powerlevel` to `0`.
3. **Alexa Voice Command:** In the Alexa Developer Console simulator, type **`set smart fan to 50`** → Middle relay (`GPIO33`) turns **ON** and AWS Thing Shadow updates `powerlevel` to `66`.

---
