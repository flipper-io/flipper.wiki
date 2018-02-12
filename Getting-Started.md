If you haven't yet picked up a Flipper board, please visit our store [here](https://flipper.io/products/flipper-carbon-developer-unit) and purchase a developer unit. All units are tested and shipped with the latest firmware.

> Please be aware that the hardware is still under development and may differ from the final product, though changes are unlikely to be made at this point.

## Install Flipper

#### Install the project dependencies

#### [Homebrew](https://brew.sh/)
```
brew tap osx-cross/avr osx-cross/arm
brew install rust libusb avr-gcc dfu-programmer arm-gcc-bin
```

#### APT
```
apt-get install build-essential libusb-1.0-0-dev
apt-get install dfu-programmer avr-libc binutils-avr gcc-avr
apt-get install libnewlib-arm-none-eabi binutils-arm-none-eabi gcc-arm-none-eabi
```

### Build the repository
```
git clone https://github.com/flipper_io/flipper.git
cd flipper
make
make install
```

### Update your device

It is likely that the firmware installed on your device is outdated, please update it using the following command.

```
make update
```

You should see the LED on the device illuminated green. Your device is now raring to go!

## Getting started using Python

#### Install the Python Language Bindings
```
make install-python
```
#### Make the LED turn blue
```python
from flipper import *
led.rgb(0, 0, 10)
```

You should see the LED on the device turn blue. Congratulations, you've successfully set up your device! You can take this example a step further by turning on a GPIO pin.

```python
from flipper import *
gpio.enable(gpio.io4);
gpio.write(gpio.io4);
```

If you have an LED attached to your Flipper board, you will see it turn on.

## Getting started without a board

If you don't have a board yet, don't worry! You can still get started using the Flipper platform using a tool that we call the Flipper Virtual Machine (FVM). You can think of FVM as the iPhone Simulator for Flipper. It lets you test Flipper applications without having a physical Flipper board attached.

To learn more about FVM go [here](https://github.com/flipper-io/flipper/tree/master/utils/fvm).