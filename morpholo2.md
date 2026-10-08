# Activity 3: Morphological Chart

The morphological chart shows different possible means or solutions for each major function of the proposed system.

| Sl. No. | Subfunctions | Means 1 | Means 2 | Means 3 | Means 4 |
|:---:|---|---|---|---|---|
| 1 | **Sensing Target** | IR Sensor | Ultrasonic Sensor | Proximity Sensor | Optical Flow Sensor |
| 2 | **Process Data from Sensor** | Arduino | NVIDIA Jetson Nano | Flight Controller | Laptop Processor |
| 3 | **Target Alert** | LED | Active Buzzer | Siren | Voice Module |
| 4 | **Open and Closing Mechanism** | Stepper Motor | Servo Motor | DC Gear Motor | Hinge Mechanism |
| 5 | **Monitoring Sensor Output** | Laptop | Smartphone | LCD | Tablet |

---

## 1. Sensing Target

Different sensors can be used to detect the target or movement.

- **IR Sensor** – Detects objects using infrared radiation.![IR Sensor diagram](https://tse1.mm.bing.net/th/id/OIP.xnE31hVGsBKqdgUt_6AgegHaHa?w=191&h=191&c=7&r=0&o=7&dpr=1.3&pid=1.7&rm=3)
- **Ultrasonic Sensor** – Measures distance using ultrasonic waves.![Ultrasonic Sensor](https://tse4.mm.bing.net/th/id/OIP.UCk1EoUcqEtPBqQV5T8GRgHaHa?w=187&h=187&c=7&r=0&o=7&dpr=1.3&pid=1.7&rm=3)
- **Proximity Sensor** – Detects the presence of a nearby object.![pr](url)
- **Optical Flow Sensor** – Detects movement by tracking changes in images.![alt](url)

## 2. Process Data from Sensor

The sensor data can be processed using different computing platforms.

- **Arduino** – Simple and low-cost microcontroller for sensor processing.
- **NVIDIA Jetson Nano** – Suitable for advanced image processing and AI applications.
- **Flight Controller** – Processes sensor data for control and movement applications.
- **Laptop Processor** – Provides high processing capability for complex data analysis.

## 3. Target Alert

Different methods can be used to alert the user when the target is detected.

- **LED** – Provides a simple visual indication.
- **Active Buzzer** – Produces an audible alert.
- **Siren** – Provides a loud warning signal.
- **Voice Module** – Provides a voice-based alert to the user.

## 4. Open and Closing Mechanism

Different mechanisms can be used to open and close the system.

- **Stepper Motor** – Provides precise rotational movement.
- **Servo Motor** – Provides controlled angular movement.
- **DC Gear Motor** – Provides continuous rotation with increased torque.
- **Hinge Mechanism** – Provides a simple mechanical opening and closing action.

## 5. Monitoring Sensor Output

Different devices can be used to monitor the sensor output.

- **Laptop** – Provides a large display and advanced monitoring.
- **Smartphone** – Allows portable monitoring.
- **LCD** – Provides a simple integrated display.
- **Tablet** – Provides a larger portable display.

---

## Morphological Chart Summary

The morphological chart provides multiple alternatives for each function of the system. 
The final design can be developed by selecting the most suitable option from each row based on:

1. Safety
2. Cost
3. Ease of use
4. Portability
5. Availability of components
6. Reliability
7. Performance

### Possible System Combination

**Sensing Target → IR Sensor**

**Data Processing → Arduino**

**Target Alert → LED / Active Buzzer**

**Opening Mechanism → Servo Motor**

**Monitoring Output → LCD**

```text
       ┌──────────────────┐
       │   Sensing Target │
       │    IR Sensor     │
       └────────┬─────────┘
                ↓
       ┌──────────────────┐
       │  Data Processing │
       │     Arduino      │
       └────────┬─────────┘
                ↓
       ┌──────────────────┐
       │    Target Alert  │
       │   LED / Buzzer   │
       └────────┬─────────┘
                ↓
       ┌──────────────────┐
       │ Opening/Closing  │
       │   Servo Motor    │
       └────────┬─────────┘
                ↓
       ┌──────────────────┐
       │ Monitor Output   │
       │       LCD        │
       └──────────────────┘![alt](url)