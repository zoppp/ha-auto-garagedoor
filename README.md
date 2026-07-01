# Smart Tesla Arrival Garage Door Opener (Home Assistant Blueprint Guide)

This guide explains how the **Tesla Auto-Opening Garage Door Automation** works, how the blueprint handles failovers for optional sensors, and how to set it up from scratch.

---

## 💡 How the Automation Works

To prevent false-positives (like your garage door opening when you're just walking around the house or driving away), this system uses a **two-stage state machine**:

```mermaid
graph TD
    A[Outside Outer Zone] -->|1. Enter Outer Zone & Connected to Car BT| B(Armed State: input_boolean.tesla_approaching_home ON)
    B -->|2. Arrive Home: Enter Home Zone OR Connect to Wi-Fi/BLE| C{Garage Closed?}
    C -->|Yes| D[Trigger: Open Garage Door & Reset Arm State]
    B -->|3. 10 Minute Timeout| E[Auto-Disarm: Reset Arm State]
```

### Stage 1: Arming (Confirmation that you are driving home)
The system only arms itself when:
1. You cross into the **Outer Zone** (e.g. 500m radius around your house).
2. **AND** your phone is currently connected to the **Tesla's Bluetooth** (confirming you are inside the car and driving, not walking or riding a bike).
3. **AND** the Tesla's shift state is in `D` (Drive), `R` (Reverse), or `N` (Neutral).
*When armed, `input_boolean.tesla_approaching_home` turns `ON` for a maximum of 10 minutes.*

### Stage 2: Triggering (Opening the door)
While the system is armed, the garage door is triggered to open the moment you get close to the house. To maximize speed and reliability, it accepts any of the following triggers:
* **GPS**: Your phone or Tesla enters the Home Zone.
* **Wi-Fi**: Your phone connects to your home Wi-Fi network.
* **BLE Proxy**: Bluetooth trackers (like Bermuda) detect your phone or Tesla in the Garage or car area.
* **Tesla Wi-Fi**: Your Tesla connects to your home Wi-Fi network (via a Ping sensor).

---

## 🛠️ Step-by-Step Setup Guide

To share and install this blueprint, follow these steps:

### Step 1: Create the Required Helper Entities
In Home Assistant, go to **Settings > Devices & Services > Helpers** and create:
1. **Approaching Helper (`input_boolean`)**:
   * Type: `Toggle`
   * Name: `Tesla Approaching Home`
2. **Strict Mode Helper (`input_boolean` - Optional)**:
   * Type: `Toggle`
   * Name: `Tesla Arrival Strict Mode`
   * *If enabled, Wi-Fi/BLE triggers will only fire if your GPS tracker has already checked into the home zone.*
3. **Vehicle Triggers Helper (`input_boolean` - Optional)**:
   * Type: `Toggle`
   * Name: `Tesla Vehicle Triggers Enabled`
   * *Used to quickly disable Tesla-specific Wi-Fi tracking triggers if needed.*

### Step 2: Configure Your Phone's Companion App
1. Open the Home Assistant app on your phone.
2. Go to **Settings > Companion App > Sensors** and enable the **Bluetooth Connection** sensor.
3. Find your Tesla's Bluetooth MAC address:
   * Check the attributes of your phone's Bluetooth connection sensor in HA Developer Tools (`sensor.<your_phone>_bluetooth_connection`) while connected to the car. Look for the MAC address of the Tesla under `paired_devices`.
4. Go to **Settings > Companion App > Location** and configure **High Accuracy Mode**:
   * Set it to turn **ON** when connected to your Tesla's Bluetooth.
   * Set it to turn **ON** when inside the **Outer Zone**.

### Step 3: Install and Configure the Blueprint
1. Copy the `tesla_auto_open_blueprint.yaml` file into your Home Assistant directory under `/config/blueprints/automation/`.
2. Reload your blueprints in Home Assistant (**Developer Tools > YAML > Blueprints Reload**).
3. Go to **Settings > Automations & Scenes > Blueprints**, find the blueprint, and click **Create Automation**.
4. Configure the inputs according to the sensors you have. Any sensor you don't have (like Tesla shift state or BLE proxy sensors) can simply be left blank—the blueprint will automatically skip those checks!

---

## 🚗 Multiple Cars & Garage Doors

If you have multiple cars and multiple garage doors (e.g., a Tesla parking in the left bay, and a second car parking in the right bay), this blueprint handles it beautifully without any code changes:

### How to set it up:
1. **Create separate helper booleans**: Create a unique `input_boolean` helper for each car (e.g. `input_boolean.tesla_approaching_home` and `input_boolean.other_car_approaching_home`).
2. **Instantiate the Blueprint twice**:
   * **Automation 1 (Tesla)**:
     - Set the target **Garage Door Cover** to your Tesla's bay door.
     - Set the **Approaching Helper** to `input_boolean.tesla_approaching_home`.
     - Set the **Bluetooth MAC Address** to your Tesla's MAC.
   * **Automation 2 (Second Car)**:
     - Set the target **Garage Door Cover** to your second car's bay door.
     - Set the **Approaching Helper** to `input_boolean.other_car_approaching_home`.
     - Set the **Bluetooth MAC Address** to your second car's Bluetooth MAC.

### Why this is safe:
Because each automation only arms when connected to its respective car's Bluetooth, they will never trigger each other. If you drive home in the Tesla, only the Tesla's garage door will open; the second car's door will remain closed.
