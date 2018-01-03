# Getting Started

If you haven't yet picked up a Flipper board, please visit our store [here](https://www.flipper.io/buy) and purchase a developer unit. All units are tested and shipped with the latest firmware.

> Please be aware that the hardware is still under development and may differ from the final product, although changes are unlikely to be made at this point.

## Install the Flipper Tools

#### Install dependencies.


#### Build the repository.
```
git clone https://github.com/flipper_io/flipper.git
cd flipper
make
make install
```

### Update the Device

It is likely that the firmware installed on your device is outdated, please update it using the following commands.

```
make install-atmegau2
make install-atsam4s
```

You device is now raring to go! Get started with the platform by running one of the example programs.

### Using Python

#### Install the Python Language Bindings
```
make install-python
```
#### Make the LED turn blue
```python
from flipper import *
led.rgb(0, 0, 10)
```

You should see the LED on the device turn blue. Congratulations, you've successfully set up your device! You can take this example a step further by turn on a GPIO pin.

```python
from flipper import *
gpio.enable(GPIO.IO4);
gpio.write(GPIO.IO4);
```

If you have an LED attached to your Flipper board, you will see it turn on.