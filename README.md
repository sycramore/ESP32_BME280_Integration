# ESP32_BME280_Integration
The current firmware reads the BME280 chip ID over I²C on an ESP32-S3, writes to the humidity control register, and logs its value before and after the write. The next step is to connect these register operations to Bosch’s SensorAPI for temperature, pressure, and humidity measurements.

![ESP32-S3 with BME280 sensor on breadboard](pictures_setup/V2_current_setup/1000023512.jpg)

## Usage (short)

Clone or download repo, open terminal within the repository folder and execute

```c
idf.py build flash monitor
```

## Usage (long)

Clone or download repo, open terminal within the repository folder, activate environment for ESP-IDF with 'get-idf'.

### Set target platform (tested on ESP32-S3)
```c
idf.py set-target esp32s3
```

### Build

```c
idf.py build > report.txt
```
 with output during and after execution in 'report.txt' 
```c
idf.py build
```

if you prefer the report on screen

### Flash and monitor

```c
idf.py flash monitor
```


### Expected terminal output

![Expected terminal output](./Expected_terminal_output.png)



## Used files

* Espressif Basic I2C master example code from IDF development kit v. 6.0 (The original version uses the MPU9250 inertial measurement unit)
* BME280_SensorAPI files bme280.c, bme280.h and bme280_defs.h accessed at 21.09.2026. The files can be found in /components/bme280.

### Choice of used files

The first setup should deliver fast results and working files. I will integrate the official Bosch repo later. Given my own experience with dependencies that lead to code failure due to changes in the dependencies I want to have one working version before integrating dependencies whose maintainence I do not control. This allows me to have a back up version that works in case changes in the dependencies cause my code to fail.

### Todo/Outline

0. Add folder issues, document common issues I had during setup of both ESP-IDF on Unix, for some ESP32 versions which port to use for UART connection to laptop (one can cause issues) and others like using a cable that can transmit no data. Sort by type of issue in subfolders.
1. Split adapted example into parts.
   a) One part only for the I2C function itself
   b) One part as interface between sensor and I2C function. Takes register as input and returns its content.
   c) Main logic
2. Use both sensor addresses 0x76 and 0x77 for the initial scan. Some pre-assembled devices as the one sold by Seengreat (at least in my test) use a configuration that results in register address 0x77 for the chip ID to be present. Mentioned in the [official datasheet](https://www.bosch-sensortec.com/media/boschsensortec/downloads/datasheets/bst-bme280-ds002.pdf) p. 32 and p. 33.
3. Display T, p, rH on laptop via UART. Forced mode, one measurement per minute, 1 x oversampling
4. Add pictures of travel setup and project progression.
5. Figure out how to pack the setup in a water proof environment for monitoring room climate in bathrooms use. According to German law electric devices installed in bathrooms need to be sufficiently protected [source in German](https://www.lsw-netz.de/fileadmin/user_upload/lsw-netz/Partner/TAB-Fachveranstaltung/17.11.2025/Neue_VDE-Bestimmungen_2025_–_Übersicht_und_Erläuterungen.pdf#page=53).
6. Add folder and pictures for potential school experiment (melting ice in summer) and ask for input from Physics teachers.
7. Add data saving mechanism (SD card)

### Explanations for Outline

0. I encountered a lot of issues during my work with the ESP32 so far. Given that it took me some time to figure them out I want to provide a resource for other users of the ESP and microcontrollers in general. 
1. Split example into parts or modules - helps debugging. Each module and each additional function should only have access to whatever system resources it truly needs to prevent errors cascading down the line.
2. SDO connected to ground results in sensor address 0x76. SDO connected to VDDIO results in sensor address 0x77.
3. The suggested settings for weather monitoring by the sensor's official datasheet (section 3.5.1). The initial idea for the setup is mold prevention in a private apartment. For that I need a setup that keeps power consumption minimal and stores data on place.
4. Many people hide their learning curve. To encourage students that step by step learning is ok and a setup can improve iteratively I want to add mine. From an ESP that didn't fit on a breadboard with a pre soldered module with jumper wires attached to the breadboard variant with self soldered pins on both sensor module and ESP microcontroller.
5. I want to know whether it is even possible for a private individual to pack the setup in a way that can be easily set up in a bathroom. It is a reason to talk to experts and learn from them. It might not be feasible and can be a warning to buy certified quality products from trusted companies. In any case it will help me learn how to build a simple embedded system from scratch. This point should also serve as a warning that a prototype setup on a breadboard does not belong in any place where it can come into contact with water!
6. I tested the raw script for temperature logging during a hot summer day with the setup next to a box of ice cream. I waited for the ice to melt and for the sensor to pick up the temperature change next to the ice while the ice melts and the surrounding temperature decreases in temperature. The idea would be for students to pick their favorite ice cream, eat a bit before and perform the experiment. Physics is a subject often hated by students and a nice snack can make thermodynamics more delicious and encouraging. Health and safety regulations may prevent such an experiment at public schools though. As a private tutor I often try to explain topics from math and physics with simple experiments. Scalar products and vector projections (the essentials of quantum information) by holding a heavy object at different angles perpendicular or orthogonal to gravity. Calculus topics such as tangents on a manifold with cutting the shell off fruits. This has proven quite beneficial so far.
