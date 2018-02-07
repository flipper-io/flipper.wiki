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

#### Creating a Device

### Endpoints

### Modules

### Creating a Module

In order to call a function on an attached Flipper device, you must first bind a device module to

### Calling Functions

To call a function, you must first create or obtain a `struct _lf_module *`. Once you have a pointer to a valid libflipper module, you can perform an invocation on one of its functions.

To invoke a function that exists within a module, you need to know its index. The index of a module function is simply its position in the module's jumptable.

```c
int module_function(uint8_t a) {
    return 0;
}
```

```c
//int result = function(0xa);
struct _lf_module _module; // Initialize this before using it.
struct _lf_arg *arg = lf_arg_create(lf_uint8_t, 0xa); // Create a new uint8_t with type 0xa.
struct _lf_ll *args = NULL; // Create an empty argument list.
lf_ll_append(&args, arg, free); // Append the argument to the argument list.
int result = lf_invoke(&_module, 0, lf_int_t, args);
```

This is the most verbose way to use the libflipper API to perform a remote procedure call to a function. If you were writing a language binding, this is the API that you would use since you most likely wouldn't have access to C style macros, or even `<flipper.h>`.

There is, however, an easier way to write this invocation. Libflipper provides several macros that make it easy and elegant to create remote procedure calls. Here is the same example as above using macros.

```c
int result = lf_invoke(&_module, 0, lf_int_t, lf_args(lf_uint8_t(0xa));
```

The `lf_args()` macro automatically builds the argument list given a set of up to 16 variadic parameters. The `lf_uint8_t()` macro takes an immediate value and manufactures the parameters that need to be provided to the `lf_args()` macro.

### Transferring Data

#### lf_push

#### lf_pull