# Connections

| RPi port | SwitchBoard port | Connection |
| -------- | ---------------- | ---------- |
|          | `SW0`            | `SWB`      |
|          | `SW1`            | `SWTCW`    |
|          | `SW2`            | `SWTCCW`   |
|          | `SW3`            |            |
|          | `SW4`            |            |
|          | `LED0`           | `LEF`      |
|          | `LED1`           | `LER`      |
|          | `LED2`           |            |
|          | `LED3`           |            |
|          | `LED4`           |            |

# Naming conventions 

Names are constructed from the prefix of the unit, reference to location/orientation, a pipe and the pin name: `<prefix><location><sub-location><sub-sub-location>...|<pin>`. 
For example `SE` + `M` + `L` + `|` + `GND` = `SEML|GND` where `SE` means servo, `M` refers to main, `L` is left and the pin is `GND`.

Prefix names: 
* `SE`: servo
* `SW`: switch
* `US`: ultrasonic sensor
* `LE`: LED
* `DI`: display
* `CA`: camera

# List of electric components





## Servos

Each digital servo has 3 wires:
* +5V (`5V`)
* PWM (`PWM`)
* GND (`GND`)

List:
* Main track servos L, R
  * `SEML`
    * `SEML|5V`, `SEML|PWM`, `SEML|GND`
  * `SEMR`
    * `SEMR|5V`, `SEMR|PWM`, `SEMR|GND`
* Turntable servo
  * `SET`
    * `SET|5V`, `SET|PWM`, `SET|GND`
* Boom servo
  * `SEB`
* Jib servo
  * `SEJ`

## Sensors

### Switches

Pins: `NC`, `NO`, `C`

<img width="743" height="446" alt="image" src="https://github.com/user-attachments/assets/562c1ce6-a662-4ff1-8556-086e1e9bfe15" />

* Turntable switches CW, CCW
  * `SWTCW`
  * `SWTCCW`
* Boom switch
  * `SWB`
* Jib switch
  * `SWJ`

### Ultrasonic

* Front, rear ultrasonic sensors
  * `USF`, `USR`

### Other

## Lights

* Front, rear LEDs
  * `LEF`, 'LEL`

## Displays

* Main display
  * `DIM`
