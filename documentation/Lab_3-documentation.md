# Documentation — A Voice-Controlled Smart Fan (ESP32, AWS IoT Core & Alexa)

## 1. Project Overview

This project converts a standard 3-speed mechanical desk fan into a cloud-connected, voice-controlled smart appliance using an **ESP32**, **AWS IoT Core**, **AWS Lambda**, and an **Amazon Alexa Smart Home Skill**.

* **Physical Control:** Four buttons (OFF, Low, Normal, High) wired to ESP32 GPIOs trigger relays to set the fan speed and synchronize the state to AWS IoT Core.
* **Voice Control:** Amazon Alexa invokes an AWS Lambda function implementing `Alexa.PowerLevelController`, which updates the AWS IoT Thing Shadow and triggers the corresponding relay on the ESP32.

### Reference Links

* Chapter code: `https://github.com/PacktPublishing/Internet-of-Things-with-ESP32/tree/main/ch12`
* External libraries: `https://github.com/PacktPublishing/Internet-of-Things-with-ESP32/tree/main/common`
* Demo video: `https://bit.ly/3xsLbdI`
* Alexa Smart Home setup: `https://developer.amazon.com/en-US/docs/alexa/smarthome/steps-to-build-a-smart-home-skill.html#prerequisites`
* `Alexa.PowerLevelController` API: `https://developer.amazon.com/en-US/docs/alexa/device-apis/alexa-powerlevelcontroller.html`
* Relay logic wiring guide: `https://ncd.io/relay-logic/`
* TXS0108E Datasheet: `https://www.ti.com/document-viewer/TXS0108E/datasheet`

---

## 2. System Architecture

### Cloud & Device Data Flow

```text
[User] <--> [Amazon Echo] <--> [Alexa Voice Service] <--> [Alexa Smart Home Skill]
                                                                    |
                                                                    v
[Smart Fan (ESP32)] <----(MQTT / Thing Shadow)----> [AWS IoT Core] <--> [AWS Lambda]
```

### Firmware Components

* **Wi-Fi Comm (`lib/wifi/app_wifi.{c,h}`):** Connects to the local Wi-Fi network in station mode and triggers the AWS task once connected.
* **GPIO Controller (`lib/hw/app_hw.{c,h}`):** Reads the four button inputs (using internal pull-up resistors) and drives the three relay outputs via the `TXS0108E` logic converter.
* **AWS Comm (`lib/aws/app_aws.{c,h}`):** Connects to the AWS IoT Core Thing Shadow (`myhome_fan1`), listens for `delta` updates on `powerlevel`, and publishes both `reported` and `desired` states when physical buttons are pressed.

---

## 3. Hardware & Wiring

### Pinout Summary

| Macro | Function | ESP32 GPIO | Direction |
| :--- | :--- | :--- | :--- |
| `APP_BTN0` | Stop / OFF (`0%`) | `GPIO19` | Input (pull-up) |
| `APP_BTN1` | Low speed (`33%`) | `GPIO18` | Input (pull-up) |
| `APP_BTN2` | Normal speed (`66%`) | `GPIO5` | Input (pull-up) |
| `APP_BTN3` | High speed (`100%`) | `GPIO17` | Input (pull-up) |
| `APP_OE` | TXS0108E Output Enable | `GPIO27` | Output |
| `APP_RELAY1` | Relay 1 (Low / `33%`) | `GPIO32` | Output (via TXS0108E) |
| `APP_RELAY2` | Relay 2 (Normal / `66%`) | `GPIO33` | Output (via TXS0108E) |
| `APP_RELAY3` | Relay 3 (High / `100%`) | `GPIO25` | Output (via TXS0108E) |

### TXS0108E Logic Level Converter Notes

* **Port A (`VA`):** 1.4V – 3.6V (connected to ESP32 `3.3V`).
* **Port B (`VB`):** 1.65V – 5.5V (connected to Relay `5V`).
* Rule: `VA` must be less than `VB`. `OE` (`GPIO27`) must be driven **HIGH** to enable outputs.

### Safety Note

For the final PCB build wired directly into a mains-powered fan, isolate all high-voltage paths and consider adding an RC snubber (e.g., Okaya `XE1201`) across each relay to protect against inductive kickback from the fan motor.

---

## 4. Cloud Backend Setup (AWS & Alexa)

### 4.1 Create the Alexa Smart Home Skill

1. Open the Alexa Developer Console (`https://developer.amazon.com/alexa/console/ask`).
2. Create a skill named **`myhome_smartfan`** using the **Smart Home** model.
3. Save the Skill ID (`amzn1.ask.skill.<unique_id>`).

### 4.2 Create the IAM Role, Policy & Lambda Function

**`lambda_trust_policy.json`:**

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "lambda.amazonaws.com" },
    "Action": "sts:AssumeRole"
  }]
}
```

**`lambda_permissions.json`:**

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogGroup",
        "logs:CreateLogStream",
        "logs:PutLogEvents",
        "logs:DescribeLogStreams"
      ],
      "Resource": "arn:aws:logs:*:*:*"
    },
    {
      "Effect": "Allow",
      "Action": ["iot:*"],
      "Resource": "arn:aws:iot:*:*:*"
    }
  ]
}
```

**AWS CLI Commands:**

```bash
aws iam create-role --role-name smartfan_lambda_role --assume-role-policy-document file://lambda_trust_policy.json
aws iam create-policy --policy-name smartfan_lambda_policy --policy-document file://lambda_permissions.json
aws iam attach-role-policy --role-name smartfan_lambda_role --policy-arn <policy_ARN>

zip lambda_package.zip lambda_function.py
aws lambda create-function \
  --function-name smartfan_lambda \
  --zip-file fileb://lambda_package.zip \
  --handler 'lambda_function.lambda_handler' \
  --runtime python3.8 \
  --role <role_ARN>
```

1. In the AWS Lambda console, add your **Alexa Smart Home** skill ID as a trigger.
2. Copy the Lambda ARN and paste it into the skill's **Default endpoint** in the Alexa Developer Console, then click **Save**.

### 4.3 Account Linking

In **ACCOUNT LINKING** inside the Alexa Developer Console:

* **Web Authorization URI:** `https://www.amazon.com/ap/oa`
* **Access Token URI:** `https://api.amazon.com/auth/o2/token`
* **Client ID / Secret:** From your Login with Amazon security profile
* **Authentication Scheme:** `HTTP basic`
* **Scope:** `profile:user_id`

Enable **`myhome_smartfan`** under **DEV SKILLS** at `https://alexa.amazon.com/`.

### 4.4 Create the AWS IoT Core Thing

**`myhome_fan1_policy.json`:**

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["iot:*"],
    "Resource": "arn:aws:iot:*:*:*"
  }]
}
```

```bash
aws iot create-thing --thing-name myhome_fan1
aws iot create-policy --policy-name myhome_fan1_policy --policy-document file://myhome_fan1_policy.json
aws iot create-keys-and-certificate \
  --certificate-pem-outfile "certificate.pem.crt" \
  --public-key-outfile "public.pem.key" \
  --private-key-outfile "private.pem.key" \
  --set-as-active
aws iot attach-policy --policy-name myhome_fan1_policy --target <certificate_ARN>
aws iot attach-thing-principal --thing-name myhome_fan1 --principal <certificate_ARN>
```

### 4.5 Lambda Power Level Normalization

The Lambda handler (`lambda_function.py`) handles `Discover`, `AcceptGrant`, `SetPowerLevel`, `AdjustPowerLevel`, and `ReportState` directives. Incoming voice percentages are normalized into discrete fan speeds before updating the Thing Shadow:

| User Input (`powerLevel`) | Normalized Shadow Value | Fan State |
| :--- | :---: | :--- |
| `0` | `0` | OFF (all relays off) |
| `1` – `33` | `33` | Low speed (`APP_RELAY1`) |
| `34` – `66` | `66` | Normal speed (`APP_RELAY2`) |
| `67` – `100` | `100` | High speed (`APP_RELAY3`) |

Deploy and test the updated package:

```bash
zip -u lambda_package.zip *.py
aws lambda update-function-code --function-name smartfan_lambda --zip-file fileb://./lambda_package.zip
aws lambda invoke --cli-binary-format raw-in-base64-out --function-name smartfan_lambda --payload file://./discovery_request.json response.json
```

---

## 5. Firmware Configuration & API Reference

### `platformio.ini`

```ini
[env:az-delivery-devkit-v4]
platform = espressif32
board = az-delivery-devkit-v4
framework = espidf
monitor_speed = 115200
lib_extra_dirs =
    ../../common/esp-idf-lib/components
build_flags =
    -DWIFI_SSID=${sysenv.WIFI_SSID}
    -DWIFI_PASS=${sysenv.WIFI_PASS}
    -DAWS_ENDPOINT=${sysenv.AWS_ENDPOINT}
board_build.embed_txtfiles =
    ./tmp/private.pem.key
    ./tmp/certificate.pem.crt
    ./tmp/AmazonRootCA1.pem
```

### `src/CMakeLists.txt`

Embeds the TLS certificates into the firmware binary:

```cmake
FILE(GLOB_RECURSE app_sources ${CMAKE_SOURCE_DIR}/src/*.*)
set(COMPONENT_ADD_INCLUDEDIRS ".")
idf_component_register(SRCS ${app_sources})
target_add_binary_data(${COMPONENT_TARGET} "../tmp/AmazonRootCA1.pem" TEXT)
target_add_binary_data(${COMPONENT_TARGET} "../tmp/certificate.pem.crt" TEXT)
target_add_binary_data(${COMPONENT_TARGET} "../tmp/private.pem.key" TEXT)
```

### Module APIs

* **`lib/wifi/app_wifi.h`**
  * `void appwifi_connect(connect_wifi_params_t);` — Connects to Wi-Fi and invokes `on_connected` or `on_failed`.
* **`lib/hw/app_hw.h`**
  * `void apphw_init(appbtn_fan_changed_f);` — Configures button inputs, relay outputs, and `APP_OE`. Calls the callback on button press.
  * `uint8_t apphw_get_state(void);` — Returns the current fan speed (`0`, `33`, `66`, or `100`).
  * `void apphw_set_state(uint8_t);` — Updates relay outputs based on cloud commands.
* **`lib/aws/app_aws.h`**
  * `#define AWS_THING_NAME "myhome_fan1"`
  * `void appaws_init(fan_state_changed_f);` — Registers the callback triggered on shadow delta updates.
  * `void appaws_connect(void *);` — Initializes and connects to the AWS IoT shadow, registers the `powerlevel` delta handler, and runs `aws_iot_shadow_yield()` in a semaphore-protected loop.
  * `void appaws_publish(uint8_t);` — Updates `reported` (and `desired`, if different) in the Thing Shadow so manual button presses are never overwritten by stale cloud deltas.

---

## 6. Test Plan & Expected Results

| Test Case | Action | Expected Hardware State | Expected Thing Shadow |
| :--- | :--- | :--- | :--- |
| **TC-01: Physical High Speed** | Press button on `GPIO17` | Relay 3 (`GPIO25`) ON | `desired: 100`, `reported: 100` |
| **TC-02: Physical OFF** | Press button on `GPIO19` | All relays OFF | `desired: 0`, `reported: 0` |
| **TC-03: Alexa Normal Speed** | Simulate `set smart fan to 50` | Relay 2 (`GPIO33`) ON | `desired: 66`, `reported: 66` |

---

## 7. Future Enhancements

* Add a temperature sensor for automatic speed adjustment.
* Adopt the Alexa Tower Fan device template.
* Implement Over-the-Air (OTA) firmware updates.
* Add a BLE GATT server for local control.