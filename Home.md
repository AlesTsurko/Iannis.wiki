## The documentation is not finished.

To construct SynthDefs UI Iannis uses its metadata. Here are the possible fields.

### `type:` `Symbol` (required)

```supercollider
(
  type: \synth
)
```

The SynthDef type. Can be `\synth` or `\effect`

### `name:` `String` (required)

```supercollider
(
  name: "Your Synth Name"
)
```

The showing name of the SynthDef. Can be different from the name of the SynthDef itself.

### `id:` `String` (required)

```supercollider
(
  id: "by.alestsurko.synthdefname"
)
```

Reversed domain plus the name of the SynthDef.

### `author:` `String` (required)

```supercollider
(
  author: "Ales Tsurko"
)
```

Your name.

### `site:` `String` (optional)

```supercollider
(
  site: "http://alestsurko.by"
)
```

Your website address.

### `description:` `String` (optional)

```supercollider
(
  description: "Description of your awesome synth."
)
```

Description of the SynthDef.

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

The page Dictionary has fields:

`name:` `String` **(optional)**

The page name.

`groups:` `Array` **(required)**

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

`key:` `Symbol` **(required)**

A SynthDef argument, which represented by the parameter.

`spec:` `ControlSpec or Symbol` **(required or optional with different UI elements)**

A ControlSpec for the parameter.

`name:` `String` **(optional)**

The parameter name. Can be different from the key.

`ui`: `Dictionary` **(required)**

UI element that will control the parameter (see the list of available controllers and their parameters bellow).

#### A parameter row is a Dictionary with keys

```supercollider
(
  isRow: 0,
  align: \right,
  parameters: []
)
```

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

## UI elements