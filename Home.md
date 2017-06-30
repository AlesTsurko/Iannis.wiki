To construct SynthDefs UI Iannis uses its metadata. Here are the possible fields.

* [Type](#type)
* [Name](#name)
* [ID](#id)
* [Author](#author)
* [Site](#site)
* [Description](#description)
* [Presets](#presets)
* [UI](#ui)
* [Pages](#pages)
* [Groups](#groups)
* [Parameters](#parameters)
  * [Parameter](#parameter)
  * [Row](#row)
  * [Column](#column)
  * [Tabbed View](#tabbed)

## Type
### `type:` `Symbol` (required)

The SynthDef type. Can be `\synth` or `\effect`

```supercollider
type: \synth
```
## Name
### `name:` `String` (required)

The showing name of the SynthDef. Can be different from the name of the SynthDef itself.

```supercollider
name: "Your Synth Name"
```

## ID
### `id:` `String` (required)

Reversed domain plus the name of the SynthDef.

```supercollider
id: "by.alestsurko.synthdefname"
```

## Author
### `author:` `String` (required)

Your name.

```supercollider
author: "Ales Tsurko"
```

## Site
### `site:` `String` (optional)

Your website address.

```supercollider
site: "http://alestsurko.by"
```

## Description
### `description:` `String` (optional)

Description of the SynthDef.

```supercollider
description: "Description of your awesome synth."
```

## Presets
### `presets:` `Array` **(required)**

An array of predefined settings. The first preset in the list should have a name of "Default" and at least the default preset is required.

A preset is a Dictionary with fields:

`name:` `String` **(optional)**

The name of the preset.

`isFactory:` `Boolean` **(required)**

Setting `false` for this parameter allows user to delete the preset from the list in runtime.

It's recommended to always define it to `true`.

`values:` `Dictionary` **(required)**

The arguments of the SynthDef and their values for the preset. Value can be a function returning the value.

```supercollider
presets: [
  (
    name: "Default",
    isFactory: true,
    values: (
      amp: 0.5,
      pan: {rrand(-1.0, 1.0)},
      cutoff: 350
    )
  )
]
```

## UI
### `ui:` `Dictionary` **(required)**

The SynthDef's UI.

The only possible parameter for now is a Dictionary with a field `pages`. 

```supercollider
ui: (
  pages: []
)
```

## Pages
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

## Groups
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

## Parameters
### `parameters:` `Array`

A parameter is a UI representation of a SynthDef argument or a specific view, representing these arguments.

A parameter object can be a simple parameter, a row of parameters or a tabbed view.

#### <a name="parameter"></a>Parameter

A simple parameter is a Dictionary with keys:

`key:` `Symbol` **(required)**

A SynthDef argument, which represented by the parameter.

`spec:` `ControlSpec or Symbol` **(required or optional with different UI elements)**

A ControlSpec for the parameter.

`name:` `String` **(optional)**

The parameter name. Can be different from the key.

`ui`: `Dictionary` **(required)**

UI element that will control the parameter (see the list of available controllers and their parameters bellow).

```supercollider
key: \amp,
name: "Amplitude",
spec: \unipolar,
ui: (
  type: \knob  
)
```

#### <a name="row"></a>Parameters Row

A parameters row is a Dictionary with keys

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
isRow: 0,
align: \right,
parameters: []
```

#### <a name="column"></a>Parameters Column

A parameters column is a Dictionary with keys

`isColumn:` `Any not nil value` **(required)**

The required key to define a column.

`align:` `Symbol` **(optional)**

The alignment of elements in the column. Possible values are:

`\left`

`\center`

`\right`

If this field is not specified `\center` will be used.

`parameters:` `Array` **(required)**

Array of parameters (the same as in the group).

```supercollider
isColumn: 0,
align: \right,
parameters: []
```

#### <a name="tabbed"></a>Tabbed View

The tabbed view is a dictionary, that has only one key:

`tabs:` `Array`

The tab is a `dictionary` with `name` and `parameters` as they are used in the `groups` (i.e. they can be a simple parameter, a row or a tabbed view itself).

```supercollider
tabs: [
  // first tab
  (
    name: "First",
    parameters: [
      (
        key: \amp,
        spec: \unipolar,
        ui: (
          type: \knob
        )
      ),

      (
        key: \pan,
        spec: \bipolar,
        ui: (
          type: \knob
        )
      )
    ]
  ),

  // second tab
  (
    name: "Second",
    parameters: [
      (
        name: "Parameter",
        key: \parameter,
        spec: \unipolar,
        ui: (
          type: \knob
        )
      )
    ]
  )
]
```