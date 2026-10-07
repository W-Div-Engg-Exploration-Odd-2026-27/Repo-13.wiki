# Activity 3: Interaction Details

## 1. Display Message

| Parameter | Interface LCD | Display Timing |
|---|:---:|:---:|
| **Spatial** | ✓ | ✓ |
| **Data** | ✓ | ✓ |
| **Material** | - | - |

### Interaction Details

- LCD is positioned on the front/top of the box for easy viewing.
- Stored personalized message is sent to the LCD for display.
- LCD and connecting wires are physically integrated with the box.

---

## 2. Send Message

| Parameter | Bluetooth Module | Store Data |
|---|:---:|:---:|
| **Spatial** | ✓ | - |
| **Data** | ✓ | ✓ |
| **Material** | - | - |

### Interaction Details

- Bluetooth module is placed inside the box with the control circuit.
- Personalized message is transmitted through Bluetooth and stored in the system.
- Bluetooth module is connected to the microcontroller using wires.

---

## 3. Create Surprise

| Parameter | Detecting Movement | Activate Message |
|---|:---:|:---:|
| **Spatial** | ✓ | ✓ |
| **Data** | ✓ | ✓ |
| **Material** | - | - |

### Interaction Details

- Movement sensor is positioned near the opening mechanism of the box.
- Movement/opening is detected and a trigger signal activates the message.
- Sensor and opening mechanism are mechanically/electrically connected to the system.

---

## Overall Interaction Flow

```text
        ┌─────────────────────────┐
        │  Personalized Message   │
        └────────────┬────────────┘
                     ↓
        ┌─────────────────────────┐
        │    Bluetooth Module     │
        └────────────┬────────────┘
                     ↓
        ┌─────────────────────────┐
        │     Microcontroller     │
        └─────────┬───────┬───────┘
                  │       │
             ┌────┘       └────┐
             ↓                 ↓
      ┌─────────────┐   ┌───────────────┐
      │     LCD     │   │ Motion Sensor │
      └─────────────┘   └───────┬───────┘
                                ↓
                       ┌─────────────────┐
                       │  Box is Opened  │
                       └────────┬────────┘
                                ↓
                       ┌─────────────────┐
                       │ Activate Message│
                       └─────────────────┘`