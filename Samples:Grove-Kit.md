# Grove Kit Samples
[Grove Kit](http://www.seeedstudio.com/depot/Grove-Starter-Kit-V3-p-1855.html) is a starter kit from Seeed that is available for any Arduíno compatible devices (like Edison and Galileo). Soletta™ Framework has a set of samples based on this kit that can be found [here](https://github.com/solettaproject/soletta/tree/master/src/samples/flow/grove-kit), many of them are the Soletta version for the samples proposed in the chart that comes with the kit, others use the kit capabilities to illustrate the use of some advanced nodes like the LCD ones.

In each sample, note that the sensors are connected to the same pins used on the fbp code (and it's config file)
. You may want to choose them, to any compatible pin - but remember to change fbp code accordingly.

## Grove Button
This is a translation of Grove_Button/Grove_Button.ino, from https://github.com/Seeed-Studio/Sketchbook_Starter_Kit_for_Arduino.git.

It's a button connected to a gpio pin configured as input (reader) that is used to trigger a LED through a gpio configured as output (writer). Press the button to turn on the LED.

See the [code](https://github.com/solettaproject/soletta/blob/master/src/samples/flow/grove-kit/grove-button.fbp).

![Grove Button](https://raw.githubusercontent.com/wiki/solettaproject/soletta/images/samples/grove-kit/grove-button.jpg)

## Grove Relay
This is a translation of Grove_Relay/Grove_Relay.ino, from https://github.com/Seeed-Studio/Sketchbook_Starter_Kit_for_Arduino.git.

Similar to 'Grove Button' sample, but triggers a relay instead of a LED.

See the [code](https://github.com/solettaproject/soletta/blob/master/src/samples/flow/grove-kit/grove-relay.fbp).

![Grove Relay](https://raw.githubusercontent.com/wiki/solettaproject/soletta/images/samples/grove-kit/grove-relay.jpg)

## Grove Buzzer
This is a translation of Grove_Buzzer/Grove_Buzzer.ino, from https://github.com/Seeed-Studio/Sketchbook_Starter_Kit_for_Arduino.git, but using a special node that allows the user to input music notes that will play in the buzzer (using PWM).

See the [code](https://github.com/solettaproject/soletta/blob/master/src/samples/flow/grove-kit/grove-buzzer.fbp).

![Grove Buzzer](https://raw.githubusercontent.com/wiki/solettaproject/soletta/images/samples/grove-kit/grove-buzzer.jpg)

## Grove LED Accumalator and Wave Generator (LED PWM)
These samples are about using PWM to control the intensity of a LED. A translations of Grove_LED/Grove_LED.ino, from https://github.com/Seeed-Studio/Sketchbook_Starter_Kit_for_Arduino.git.

The same setup serves both:
![Grove LED PWM](https://raw.githubusercontent.com/wiki/solettaproject/soletta/images/samples/grove-kit/grove-led-pwm.jpg)

### LED - Accumulator
It exemplify the usage of the accumulator node type in order to do the original file's looping.

See the [code](https://github.com/solettaproject/soletta/blob/master/src/samples/flow/grove-kit/grove-led-accumulator.fbp).

### LED - Wave Generator
This sample is a more direct, less verbose way of doing the original file's looping, though the Wave Generator node.

See the [code](https://github.com/solettaproject/soletta/blob/master/src/samples/flow/grove-kit/grove-led-wave-generator.fbp).

## Grove Sound Sensor
This is a translation of Grove_Sound_Sensor/Grove_Sound_Sensor.ino, from https://github.com/Seeed-Studio/Sketchbook_Starter_Kit_for_Arduino.git.

It convert the analog input readings from a sound sensor and compares with a threshold value to decide if a LED connected to a gpio pin should be turned on/off. Note that the ambient noise can impact the output of this sample, so it may be necessary to change the threshold to a value more appropriated to your room.

See the [code](https://github.com/solettaproject/soletta/blob/master/src/samples/flow/grove-kit/grove-sound-sensor.fbp).

![Grove Sound](https://raw.githubusercontent.com/wiki/solettaproject/soletta/images/samples/grove-kit/grove-sound-sensor.jpg)

## Grove Light Sensor
This is a translation of Grove_Light_Sensor/Grove_Light_Sensor.ino, from https://github.com/Seeed-Studio/Sketchbook_Starter_Kit_for_Arduino.git.

Similar to 'Grove Sound Sensor' sample, but uses a light sensor connect to a analog input pin and, instead of the raw output from the sensor, uses a custom node to convert the sensor signal into a luminance value.

See the [code](https://github.com/solettaproject/soletta/blob/master/src/samples/flow/grove-kit/grove-light-sensor.fbp).

![Grove Light](https://raw.githubusercontent.com/wiki/solettaproject/soletta/images/samples/grove-kit/grove-light-sensor.jpg)

## Grove Rotary Angle Sensor

This is a translation of Grove_Rotary_Angle_Sensor/Grove_Rotary_Angle_Sensor.ino, from https://github.com/Seeed-Studio/Sketchbook_Starter_Kit_for_Arduino.git. But uses a special node (grove/rotary-sensor) to convert the raw input readings from the sensor in degrees. Then, the value is displayed in the LCD sensor connect via I2C through another special node that aims to simplify the LCD usage.

See the [code](https://github.com/solettaproject/soletta/blob/master/src/samples/flow/grove-kit/grove-rotary-angle-sensor.fbp).

![Grove Rotary Angle](https://raw.githubusercontent.com/wiki/solettaproject/soletta/images/samples/grove-kit/grove-rotary-angle-sensor.jpg)

## Grove Temperature Sensor

Similar to 'Grove Rotary Angle Sensor' sample, but uses a special node that converts the input from the temperature sensor in an appropriate unit (K, C or F) to display in the LCD.

See the [code](https://github.com/solettaproject/soletta/blob/master/src/samples/flow/grove-kit/grove-temperature-sensor.fbp).

![Grove Temperature Sensor](https://raw.githubusercontent.com/wiki/solettaproject/soletta/images/samples/grove-kit/grove-temperature-sensor.jpg)

## Grove LCD Samples

This set of samples exemplifies the usage of a variety of features of nodes wrote specifically to make LCD usage in flow a little easier. It also highlight how to do string format using flow based programming. All samples are meant to be used with the assembly illustrated bellow (a LCD connect via I2C).

See the [code](https://github.com/solettaproject/soletta/tree/master/src/samples/flow/grove-kit/lcd).

![Grove LCD](https://raw.githubusercontent.com/wiki/solettaproject/soletta/images/samples/grove-kit/grove-lcd.jpg)