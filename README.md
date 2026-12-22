# Nritya Saathi

**Dance you can feel.** Nritya Saathi ("dance companion") is a vibrating band that tells blind children which dance step comes next, one beat before they need to do it.

![The band on a wrist](images/band-on-wrist.jpg)

## See it in action



https://github.com/user-attachments/assets/eef49c67-0b93-4a95-924e-a3a02a74f02c



## The problem

Dance is taught by showing: the teacher demonstrates and the class copies. A child who can't see misses which limb to move, in which direction and on which beat. In a big class, a teacher can't guide every child by hand.

Other wearables, such as Neosensory Buzz and SUBPAC, let people feel sound or music. This one tells the dancer **what to do next**.

## How it works

1. The teacher taps out a routine in a phone app.
2. The routine goes to the band over Bluetooth and is saved there.
3. The song plays.
4. The band buzzes each step's pattern one beat early, so the child moves on time.

One phone is designed to cue a whole class at once.

| Step | Pattern | What you feel |
|---|---|---|
| Clap | ● | One short buzz |
| Jump | ● ● | Two short buzzes |
| Turn | ▬ | One long buzz |
| Step right | ● ▬ | Short, then long |
| Step left | ▬ ● | Long, then short |
| Arms up | ● ● ● | Three short buzzes |

Teachers can rename the steps. The prototype handles up to 6 lines of 8 counts, set to *Twinkle Twinkle Little Star*.

## Hardware

| Part | Job |
|---|---|
| ESP32-C3 SuperMini | Runs the band and handles Bluetooth |
| DRV2605L haptic driver | Shapes crisp short and long buzzes |
| 8 mm LRA motor | Makes the buzz |
| 400 mAh LiPo battery | Power |
| TP4056 board | USB-C charging |
| Slide switch | On and off |

| Electronics | Printed housing | Housing design |
|---|---|---|
| ![Soldered electronics](images/electronics.jpg) | ![3D-printed housing](images/housing.jpg) | ![Housing design](images/housing-design.jpg) |

The lid presses the motor against the skin, so the buzz is easy to feel.

<details>
<summary>Wiring</summary>

| From | To |
|---|---|
| Battery + and − | TP4056 B+ and B− |
| TP4056 OUT+ | Slide switch, then ESP32-C3 5V |
| TP4056 OUT− | ESP32-C3 GND and DRV2605L GND |
| ESP32-C3 3V3 | DRV2605L VCC and EN |
| ESP32-C3 GPIO 0 | DRV2605L SDA |
| ESP32-C3 GPIO 1 | DRV2605L SCL |
| DRV2605L O+ and O− | LRA motor |

The DRV2605L's IN pin stays unconnected. Check the markings on your own boards before soldering, because layouts vary.

</details>

## Testing

The prototype passed all five tests, each with a pass mark set in advance.

| Test | Pass mark |
|---|---|
| Timing | Every step buzzes one beat before its count |
| Recognition | 3 wearers with eyes closed get at least 8 of 10 patterns right |
| Fit | Stays put through a 2-minute routine with turns and jumps |
| Battery | Lasts a full class, about 1 hour |
| Feedback | A dance teacher would use it in class |

## What's next

- **Trial it with blind children.** The recognition test used wearers with their eyes closed, so a proper trial is the priority.
- **Make left and right easier to tell apart.** The teacher found them too similar for five-year-olds.
- **Speed up class setup.** Pairing 30 bands takes too long.
- **Add more songs**, including faster ones.

## About

Nritya Saathi began as a student team project at Plaksha University in 2026. This page is maintained by [Rehaan Kapur](https://github.com/Rehaan1201). The firmware and app code aren't published here yet.
