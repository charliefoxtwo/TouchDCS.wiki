# Creating a new layout
Use the TouchOSC editor to create a new layout. Tips:
 - when creating a new component, you must set the OSC configuration in the editor
   - if possible, name it the same as the DCS-BIOS control (e.g, the control `IAS_EU` should have an OSC address of `/IAS_EU`). If this is not possible (maybe because you have multiple controls for a single bios component) see [Configuring a layout](#configuring-a-layout) for more information.
 - behavior of TouchOSC "rotaries" appears to be hit and miss, for me at least. The rotary seems to constantly reset itself to 0 when no data is applied.

# Adding a sync button
TouchDCS needs some way of knowing what layout you're using, so it knows which config file to consider when translating between DCS-BIOS and TouchOSC.

### Configuration file
Your layout configuration file is required to have a section with a key `"syncAddress"`. You can set this to whatever you want, but try to make it something unique. If two sync addresses are used in different config files, only the first file loaded will be considered.

### TouchOSC editor
In order for TouchDCS to know which layout you're using, you'll need to send data from an OSC address matching your sync address. This is most easily done with a button. If your sync address is `1337Panel`, you should create a button with the OSC address `/1337Panel`. Pressing this button will let TouchDCS know which config to use for your device.

### Status
TouchDCS will send a `1` to any currently-connected OSC layout at the address `<syncAddress>_STATUS`. You can use the TouchOSC LED component in order to give some visual indication when your device is connected. Using our previous example, your LED should have the OSC address `/1337Panel_STATUS`.

> ⚠️ TouchDCS will **NOT** send a 0 if the active configuration has changed or the device has disconnected. As such, you may not find this to be very useful.


# Configuring a layout

Layouts are configured via .json files. Create new json file and name it whatever you want (e.g. `1337Panel.json`).

> ℹ️ If you need a JSON refresher try [here](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Objects/JSON), or refer to the sample configurations

### Getting started
It's advised that you add `"$schema": "https://github.com/charliefoxtwo/TouchDCS/blob/main/Configuration/Schema/LayoutConfiguration.json.schema"` to your configuration file to help with type checking.

### Setting your sync address
Add your sync address `"syncAddress": "1337Panel"`.

### Property configuration
Any special property configuration can be done under the `"properties"` key.

Most controls (where the OSC address matches the BIOS address) shouldn't require any configuration. This includes using buttons for buttons, using faders for axis control or axis reporting, and using labels for data reporting.

A property must have a key name matching its OSC name (without the leading slash). The value of the property is an object with a number of optional settings.

#### Multitoggle Exclusives

If you want to use toggle switches to control a selector, or anything in an aircraft with more than two states, this configuration might help you get started:
```json
{
    "controlType": "MultiToggleExclusive",
    "orientation": "Vertical",
    "invertOrientation": true
}
```

- `controlType` can be one of many control types (most of which don't have any special behavior). In this case `MultiToggleExclusive` _does_ have special behavior defined for this use case.
- `orientation` is **required** when configuring a `MultiToggleExclusive` control.
- `invertOrientation` just reverses the control order. If you find your top toggle button is selecting the bottom control in DCS or vice-versa, try this flag.

#### Stepping up/down
If you want to use push buttons to step through multiple states, this might help:
```json
{
    "biosProperty": "<bios property name>",
    "receiveData": "button",
    "ignoreSetState": true,
    "fixedStepOverride": 1
}
```
- `biosProperty` specifies the actual name of the bios property. You don't need this if your control name matches the bios property, but since you'll probably have an up/down button and want to configure each differently (e.g. `"fixedStepOverride": -1`) this will probably be necessary.
- `controlType` specifying `button` along with the below property lets TouchDCS know that this is a button and it shouldn't try to send the output value back.
- `ignoreSetState` most controls in DCS-BIOS offer a set_state functionality where you can directly set the value. This flag tells TouchDCS not to use that functionality.
- `fixedStepOverride` when stepping through a selector, this will likely be `1` or `-1`.

#### Stepping axes up/down
Or if you want to step through a rotary or other axis-type control, try this one:
```json
{
    "biosProperty": "<bios property name>",
    "controlType": "button",
    "ignoreSetState": true,
    "fixedStepOverride": 100
}
```
- `fixedStepOverride` Most axis-esque controls in DCS-BIOS have values from 0-65535. This tells DCS-BIOS how much to increase/decrease by.

#### Remapping string outputs
Sometimes, the string that DCS-BIOS outputs for a control might not be particularly useful. In these cases, you can tell TouchDCS to remap that string to something slightly more useful.
```json
{
    "reMap": {
        "O": "LB"
    }
}
```
- `reMap` maps a string received from DCS-BIOS to a different string. This is useful for certain aircraft which return certain characters in strings to represent stylized characters in a special font (in this case, the Viggen returns `O` in place of a stylized `LB`).
#### A note on encoders
Encoders seem to work well enough, though since you can't adjust the granularity of them YMMV.

When adding an encoder to a layout, you MUST set the **Value Range** in the TouchOSC editor to `From: -1` and `To: 1`. Otherwise, your encoder will only work going forwards, and not backwards.

# Adding a layout to TouchDCS
You can put your new config file wherever you want, but it's probably best if you keep your configs together. If you're putting it somewhere new, make sure you add a folder to the general configuration under `osc` -> `configLocations`.

# Using your new layout
Load up DCS, and load into a mission. Press your sync button, and you should see the following log message:
```
[ INFO] :: BiosOscTranslator :: Configuration loaded -> {<sync address>}
```

That's it! You're good to go.