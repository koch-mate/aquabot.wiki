# Connections

| RPi port | SwitchBoard port | Connection |Tested |
| -------- | ---------------- | ---------- |-------|
| 7 - `GPIO4`         | `SW0`            | `SWB`      |       |
| 11 - `GPIO17`         | `SW1`            | `SWTCW`    |       |
| 13 - `GPIO27`         | `SW2`            | `SWTCCW`   |       |
|          | `SW3`            |            |       |
|          | `SW4`            |            |       |
| 16 - `GPIO23`         | `LED0`           | `LEF`      | PASS      |
| 18 - `GPIO24`         | `LED1`           | `LER`      | PASS      |
|          | `LED2`           |            |       |
|          | `LED3`           |            |       |
|          | `LED4`           |            |       |


![](https://i.sstatic.net/yHddo.png)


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

<img width="883" height="354" alt="image" src="https://github.com/user-attachments/assets/8da87a43-a322-474e-939f-1b559875c1ef" />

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

<img width="680" height="399" alt="image" src="https://github.com/user-attachments/assets/d536e9b1-67bf-4cc0-a50d-0484092c0e9b" />


### Other

## Lights

* Front, rear LEDs
  * `LEF`, `LEL`

## Displays

* Main display
  * `DIM`
