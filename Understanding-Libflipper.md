libflipper is the platform level library that sits between developers and the Flipper hardware itself. libflipper manages attaching devices as well as loading code and constructing and performing remote procedure calls to these attached devices. It is possible to use the Flipper platform without understanding the mechanics of this library, but if you are interested in contributing to this project, this is a mandatory read.

### Devices

The base type of the libflipper library is the device type. The C type of a device is `struct _lf_device *`. All of the types exposed by libflipper are prefixed with `lf_` to indicate that they belong to libflipper. The first function that should be called in any program that uses a flipper device is `flipper_attach()`. This function will return a pointer to the first device available over USB. If multiple devices are plugged in, it is not deterministic which device will be attached.

```c
struct _lf_device *device = flipper_attach();

if (!device) {
    // failed to attach device
}
```

For most applications, the result of calling this function can be discarded because libflipper maintains an intern pointer to the most recently attached device and directs all communications to this device. Once a device is attached, any of the standard modules can be called.

### Selecting

If you attach multiple Flipper devices, for example one over USB and one over the network, you will need to select which one libflipper sends commands to.

```c
struct _lf_device *usb_device = flipper_attach();
// the usb device is the selected device now

struct _lf_device *network_device = flipper_attach_hostname("192.168.1.28");
// the network device is the selected device now

flipper_select(usb_device);
// the usb device is the selected device now
```

It is not necessary to select a device unless you have multiple devices attached at once. libflipper will automatically select a device as soon as it is successfully attached.