This guide is only guaranteed to work for the latest version of Ensign.

Banner shapes are data-driven and can be added via resource packs that must be present on both the client and server. Example structure:

```
|- pack.mcmeta
|- pack.png
|- assets
   |- example_resource_pack
      |- banner_shapes
         |- example_banner_shape.json
|- data
   |- example_resource_pack
      |- banner_shapes.json
```

The file `example_banner_shape.json` defines the model for your banner shape. It must be of the form:

```json
[
  {
    "offset": [float, float, float],
    "size": [float, float, float]
  },
  ...
]
```

It's recommended to use the [banner model creator](https://diacritics-owo.github.io/ensign/). Look in https://github.com/diacritics-owo/ensign/tree/main/src/main/resources/assets/ensign/banner_shapes for examples.

`banner_shapes.json` is not strictly necessary to have, as you can get your custom banner shape with the `/data` command, but you will not be able to set it with shears without adding it to the list.

```json
{
  "replace": false,
  "values": [
    "example_resource_pack:example_banner_shape"
  ]
}
```

Don't forget to provide translation strings (e.g. `banner.shape.example_resource_pack.example_banner_shape`), since the banner type is shown in the item tooltip.