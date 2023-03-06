### Fan Driver Board [I02]
**version: 1.5**

* Description:
   * I2C driving FAN
      * Connecting to Raspberry Pi by mini_hub board (long range I2C connector),
         * **!!! Warning, It is not compatible with standard I2C !!!**
      * Power supply for fan:
        * from Raspberry pi (step up voltage convertor) and set internal VPP (iVPP) by trimmer from 5 - 24V (max 1A slow fuse)
           * measure voltage at probe SV1 or between GND & VPP test pins at the PCB
           * trim voltage with trimmer resistor TR1
        * external Power supply connected to Port X2. Pushing connector into X2 will set off internal step-up convertor
      * FAN connector is connector J4, it is designed as 4 pin FAN with tachometer
      * Chip dedicated for fan management emc2301 could lock content of register. Pushing reset button will unlock the locked registers
      * two I2C buses could be connected to the board at Ports J1 & J2
   * I2C communication ports:
      * Port J1,J2: short range port for short cable max length of network 30cm (tested 20 cm)
      * Port J3: wide range I2C port for long cable, max length of network 25m (tested 3m)
   * FAN port J4:
      * Board is designed for 4 pin FAN managed by PWM and with tachometer (sensor)
   * Measure current at probe:
      * switch of two micro switches when you want to measure current
      * micro switches are on (default status)
   * Alert pin of EMC2301 chip at the board (also ALERT LED diode)
   * At the bottom side of board could be added I2C eeprom chip from 24c01 - 24c1024 for internal use
   * I2C line are voltage protected
   * Electromagnetic compatible (EMC)

![fan_driver v1.3](https://github.com/mamin27/ecomet_i2c_raspberry_tools/blob/master/wiki/_i2c_boards/_fan_board/fan_driver_v1.5.png)

[Picture Zoom](_fan_board_z)