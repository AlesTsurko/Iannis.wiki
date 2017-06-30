## UI elements

* [Button](#button)
* [Check Box](#check)
* [Number Box](#number)
* [Knob](#knob)
* [Horizontal Slider](#hslider)
* [Vertical Slider](#vslider)
* [Horizontal Range Slider](#hrslider)
* [Vertical Range Slider](#vrslider)
* [Pop Up Menu](#popup)
* [Recorder/Sample Browser](#recorder)
* [ADSR Envelope](#env_adsr)
* [X/Y](#xy)

The UI element is the element, which specified in the field `ui` of a parameter Dictionary.

Each element has fields:

`align:` `Symbol` **(optional)**

`\left`, `\center`, `\right`. If not specified `\center` will be used.

`type:` `Symbol` **(required)**

Defines what kind of UI will be used. There are extra-options for some of the types of UI.

Bellow is a list of all the available UI elements with their options.

#### `\button`

A button. The `spec` is not needed.

This element requires additional field `states:` `Array`. Where each item of the array is an object with a `name:` `String` and `value:` `Function`, that will be evaluated and assigned on initialization.

It's also has an optional `width` field. The `width` is a `button`'s width in pixels.

```supercollider
ui: (
  type: \button,
  width: 90,
  states: [
    (
      name: "First",
      value: {"first value generator".postln;1}
    ),
    (
      name: "Second",
      value: {"second value generator".postln;2}
    ),
    (
      name: "Third",
      value: {"third value generator".postln;3}
    )
  ]
)
```

#### `\check`

A check box. The `spec` is not needed.

Returns `0` or `1`, where `0` — `false`, `1` — `true`.

```supercollider
key: \parameter,
name: "Is true?",
ui: (
  type: \check
)
```

#### `\number`

A number box. The `spec` in the parent parameter object is required for this element.

```supercollider
spec: \bipolar,
name: "Pan",
ui: (
  type: \number
)
```

#### `\knob`

A knob or a "rotary slider". The `spec` in the parent parameter object is required for this element.

```supercollider
spec: \unipolar,
ui: (
  align: \left,
  type: \knob
)
```

#### `\hslider`

A horizontal slider. The `spec` in the parent parameter object is required for this element.

```supercollider
spec: \bipolar,
ui: (
  align: \right,
  type: \hslider
)
```

#### `\vslider`

A vertical slider. The `spec` in the parent parameter object is required for this element.

```supercollider
spec: \freq,
ui: (
  type: \vslider
)
```

#### `\hrslider`

A horizontal range slider. The `spec` in the parent parameter object is required for this element.

Output is an array, where:

```supercollider
[
  loValue,
  hiValue
]
```

```supercollider
spec: \unipolar,
ui: (
  type: \hrslider
)
```

#### `\vrslider`

A vertical range slider. The `spec` in the parent parameter object is required for this element.

Output is an array, where:

```supercollider
[
  loValue,
  hiValue
]
```

```supercollider
spec: \unipolar,
ui: (
  type: \vrslider
)
```

#### `\popup`

A pop up menu. The `spec` is not required.

This element require additional field `items:` `Array`. Where each item is an object with a `name:` `String` and `value:` `Function`, which will be evaluated and assigned on initialization.

```supercollider
type: \popup,
items: [
  (
    name: "Rectangle",
    value: {
      var signal, bufSize = 8192;
      signal = Signal.rectWindow(bufSize);
      buffer = Buffer.loadCollection(Server.default, signal);

      // return
      buffer.bufnum;
    }
  ),
  (
    name: "Hanning",
    value: {
      var signal, bufSize = 8192;
      signal = Signal.hanningWindow(bufSize);
      buffer = Buffer.loadCollection(Server.default, signal);

      // return
      buffer.bufnum;
    }
  )
]
```

#### \recorder

A sample recorder and browser. The `spec` is not required.

The element sets `bufnum` of selected audio file to the SynthDef argument. 

To define a value for a preset with this element, use a path to an audio file (or a function, which return the path):

```supercollider
presets: [
  (
    name: "Default",
    isFactory: true,
    values: (
      bufnum: "path/to/audio/file"
    )
  )
]
```

#### \env_adsr 

An ADSR envelope editor. The `spec` is not required.

The element returns array, where:

```supercollider
[
  /*attack time*/, 
  /*decay time*/,
  /*sustain amp*/, 
  /*release time*/, 
  /*attack curve*/,
  /*decay curve*/,
  /*release curve*/
]
```

Note that you also have to define the argument as an array. For example:

```supercollider
SynthDef("env_example", {arg env = #[0.1, 0.1, 1, 0.5, 0, 0, 0], gate = 1, freq;
  var envelope = EnvGen.kr(Env.adsr(env[0], env[1], env[2], env[3], 1, env[4..6]), gate, doneAction: 2);
  var sin = SinOsc.ar(freq, 0, envelope);

  Out.ar(0, sin!2);
});
```

#### `\xy`

An X/Y controller. The `spec` is required here as an array of two `specs`, where:

```supercollider
[
  xAxisSpec,
  yAxisSpec
]
```

Returns array:

```supercollider
[
  xValue,
  yValue
]
```

```supercollider
key: \filter,
spec: [  
  ControlSpec(80, 16000, \exp, 0.1, 400, "Hz"),
  ControlSpec(0.1, 3, \lin, 0, 1)
],
ui: (
  type: \xy
)
```