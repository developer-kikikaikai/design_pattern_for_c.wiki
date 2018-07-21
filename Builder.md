Here, only show simply explain *what is this pattern*.
Base of this page is *How to use library?* and *When it can help you?*.

And this library contains my preference, and maybe custom pattern for my preference a little.

## What is Builder pattern?

Simply definition in here:

- By using this class design pattern, easy to use complex initialization of some class.

## How to show by C?

- Separate this library and plugin libraries. This library construct initialization sequence by using *Builder interface* implemented in plugin libraries.
- User only call "construct" API of this library, it is do all by using a plugin library.
- *Builder interface* can define by user in config file. And a plugin library don't need to implement all interface method if you don't need.

Please see [here](https://qiita.com/developer-kikikaikai/items/1b42e7a5f96e3766c7a6) (Japanese website) more detail.

## design

### Class

<img width="1158" alt="builder_lib_real.png" src="https://github.com/developer-kikikaikai/design_pattern_for_c_doc/blob/master/base_classdesign/builder.png">


### API Definition

Please see [Doxygen](https://developer-kikikaikai.github.io/design_pattern_for_c_doc/docs/dir_938087f6682b887e646b2ed5f222ad83.html).
Raw code is [here](https://github.com/developer-kikikaikai/design_pattern_for_c/blob/master/builder/include/lower_layer_director.h)

#### How to use:

1. User set a plugin name and a `Builder interface` definition related to setting file in `lower_layer_director_new`, and create `LowerLayerDirector` class.
2. `lower_layer_director_construct` is do all initialization sequense, related to `Builder interface` setting file. Calling order is from top to down in conf file.
3. If the plugin library doesn't impelement some method of `Builder interface` will be skipped by this library.
4. After calling all, this library notify result by a callback API. If success, User can use interfaces defined in the plugin library.
5. To finish to use all, all `lower_layer_director_free`.

I explain detail of `Builder interface` setting conf file, and an interface class after using construct defined in the plugin library.

**`Builder interface` setting conf file**

```shell:sample.conf
# # is comment, / after function name is comment too.
# Please write function name like interface to implement plugin
# Please define function according to following format now. (initial_parameter is set by plugin)
# int function (void * initial_parameter)
# 
# initial_parameter image: plugin_library=> controll device to set IP address. initial_parameter => ip address setting by plugin.
#
# In this case, builder library call llbuilder_initial_name_1 and llbuilder_initial_name_2 in this order. If plugin doesn't implement one of both, skip function call.
llbuilder_initial_name_1
llbuilder_initial_name_2
```

**`an interface class after using construct`**

Creating an interface class definition is in [lower_layer_builder.h](https://github.com/developer-kikikaikai/design_pattern_for_c/blob/master/builder/include/lower_layer_builder.h)

If a plugin library has interfaces which can use after `lower_layer_director_construct`, please create instance by using `lower_layer_builder_instance_new`.
This builder library provides this interface class instance by the LowerLayerDirector member `lower_layer_interface`.

### **sample**

Situation:
By using this builder library, User initialize IP address and control connect/disconnect by using a plugin interface.

`Builder interface` setting conf file is following:

```device_plugin.conf
llbuilder_load_driver//load driver if need, if OS support this devuce, don't need to implement
llbuilder_initial_device//initialize device, as set IP, ...
#Interface, defined in device_plugin_if.h
```

1. `llbuilder_load_driver`⇒a plugin loads device.
2. `llbuilder_initial_device`⇒a plugin sets IP address.

And There are two plugins:

1. `libusb_device_plugin.so`⇒A USB wifi device control library. Because my PC **not have** this driver into OS, it have to need `llbuilder_load_driver`.
2. `libossupport_device_plugin.so`⇒A device supported OS. My OS can loads device automatically, it only need to implement `llbuilder_initial_device`.

Like as this, there are some initialize sequence. So in a plugin side, it's OK not to implement if you don't need.
And this initialize parameter will set by a plugin side, User only call `lower_layer_director_construct` with an instance of structure defined in a plugin side, it update like automatically (really all of them is doing into a plugin library).

Ex: initialize parameter definition: You can separate definition related to plugins.

```C
typedef struct ossupport_device_ {
        char device_name[64];
        char ipaddress[64];
} ossupport_device_s;
#endif

typedef struct wifi_device_ {
        char device_name[64];
        char ipaddress[64];
        char ssid[64];
} wifi_device_s;
```

In this case, User can't connect to internet after calling `lower_layer_director_construct`.
So the plugin side define interface.

```C:device_plugin_if.h
struct device_plugin_interface;
typedef struct device_plugin_interface device_plugin_interface_t, *DevicePluginInterface;

struct device_plugin_interface {
        void (*connect)(DevicePluginInterface this);
        void (*disconnect)(DevicePluginInterface this);
};
```

- Plugin side:
    - After success to construct, please use connect/disconnect to start connecting/disconnecting internet.
      By using it, User can only construct both devices, choose device and connect by using this interface.

- User side:
    - IP? Devie? I don't know. It is up to `lower_layer_director`!

[sample user side code](https://github.com/developer-kikikaikai/design_pattern_for_c/tree/master/builder/test) and [plugin](https://github.com/developer-kikikaikai/design_pattern_for_c/tree/master/builder/sample_plugin), [conf](https://github.com/developer-kikikaikai/design_pattern_for_c/blob/master/builder/conf/sample.conf)

This is sample, so real device can't work this plugin :)

A test program run without option => wifi, with option => OSS support device(ethernet).

### Operating environment

Support Linux

I check:
- Ubuntu 18.04 Desktop
- Ubuntu 14.04 Desktop
- Cent OS 7.5.1804
- Cent OS5.1