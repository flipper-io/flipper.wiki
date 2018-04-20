This Wiki page details how to use Python to control a Flipper board.

#### Install the Python Bindings

To use Flipper from Python you will need to install the Python bindings. We are working on getting an entry in the [python package index](https://pypi.python.org/pypi) which will let users install the bindings using `pip`. But until then it's easy to install the bindings manually.

Navigate to the root of the [repository](http://github.com/flipper-io/flipper) and run the install command.

```
make install-python
```

### Writing a simple program

#### Make the LED turn blue
```python
from flipper import *
attach()
led.rgb(0, 0, 10)
```
### Turning on an IO pin.
```python
from flipper import *
gpio.enable(gpio.IO_4, 0);
gpio.write(gpio.IO_4, 0);
```