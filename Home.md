To construct SynthDefs UI Iannis uses its metadata. Here are the possible fields.

### `type:` `Symbol` (required)

The SynthDef type. Can be `\synth` or `\effect`

```supercollider
(
  type: \synth
)
```

### `name:` `String` (required)

The showing name of the SynthDef. Can be different from the name of the SynthDef itself.

```supercollider
(
  name: "Your Synth Name"
)
```

### `id:` `String` (required)

Reversed domain plus the name of the SynthDef.

```supercollider
(
  id: "by.alestsurko.synthdefname"
)
```

### `author:` `String` (required)

Your name.

```supercollider
(
  author: "Ales Tsurko"
)
```

### `site:` `String` (optional)

Your website address.

```supercollider
(
  site: "http://alestsurko.by"
)
```

### `description:` `String` (optional)

Description of the SynthDef.

```supercollider
(
  description: "Description of your awesome synth."
)
```

### `ui:` `Dictionary` **(required)**

The SynthDef's UI.

The only possible parameter for now is a Dictionary with a field `pages`. 

```supercollider
ui: (
  pages: []
)
```

### `pages:` `Array` (required)

Tabbed view, where each page is a tab. At least one page is required.

The page Dictionary has fields:

`name:` `String` **(optional)**

The page name.

`groups:` `Array` **(required)**

```supercollider
pages: [
  (
    name: "OSC 1",
    groups: []
  ),
  (
    name: "OSC 2",
    groups: []
  )
]
```

### `groups:` `Array`

A group is a dictionary. The possible fields are:

`name:` `String` **(optional)**

The group name.

`parameters:` `Array` **(optional)**

The parameters objects (see bellow).

```supercollider
groups: [
  (
    name: "Synth",
    parameters: []
  ),
  (
    name: "Envelope",
    parameters: []
  )
]
```

### `parameters:` `Array`

A parameter is a UI representation of a SynthDef argument.

A parameter object can be a simple parameter or a row of parameters.

#### A simple parameter is a Dictionary with keys:

`key:` `Symbol` **(required)**

A SynthDef argument, which represented by the parameter.

`spec:` `ControlSpec or Symbol` **(required or optional with different UI elements)**

A ControlSpec for the parameter.

`name:` `String` **(optional)**

The parameter name. Can be different from the key.

`ui`: `Dictionary` **(required)**

UI element that will control the parameter (see the list of available controllers and their parameters bellow).

```supercollider
(
  key: \amp,
  name: "Amplitude",
  spec: \unipolar,
  ui: (
    type: \knob  
  )
)
```

#### A parameter row is a Dictionary with keys

`isRow:` `Any not nil value` **(required)**

The required key to define a row.

`align:` `Symbol` **(optional)**

The alignment of elements in the row. Possible values are:

`\left`

`\center`

`\right`

If this field is not specified `\center` will be used.

`parameters:` `Array` **(required)**

Array of parameters (the same as in the group).

```supercollider
(
  isRow: 0,
  align: \right,
  parameters: []
)
```

## UI elements

The UI element is the element, which specified in the field `ui` of a parameter Dictionary.

Each element has fields:

`align:` `Symbol` **(optional)**

`\left`, `\center`, `\right`. If not specified `\center` will be used.

`type:` `Symbol` **(required)**

Defines what kind of UI will be used. There are extra-options for some of the types of UI.

Bellow is a list of all the available UI elements with their options.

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

#### `\popup`

A pop up menu. The `spec` is not required.

This element require additional field `items:` `Array`. Where each item is an object with a `name:` `String` and `value:` `Function`, which will be evaluated and assigned on initialization.

```supercollider
type: \popup,
items: [
  (
    name: "Rectangle",
    value: {
      var buffer, signal;
      var bufSize = 8192;
      buffer = Buffer.alloc(Server.default, bufSize, 1);
      signal = Signal.rectWindow(bufSize);
      buffer.loadCollection(signal);

      // return
      buffer.bufnum;
    }
  ),
  (
    name: "Hanning",
    value: {
      var buffer, signal;
      var bufSize = 8192;
      buffer = Buffer.alloc(Server.default, bufSize, 1);
      signal = Signal.hanningWindow(bufSize);
      buffer.loadCollection(signal);

      // return
      buffer.bufnum;
    }
  )
]
```

#### \recorder

A sample recorder and browser. The 'spec' is not required.