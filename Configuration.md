Configuration files define what operations are to be performed by the reorganiser, i.e. which columns will the target file have, with what content, and from which content of the source file. Each row of the source file will be processed separately but in order, from top to bottom, and output in the target file in the same order as the source file, transformed according to configuration.
They are written in [YAML](https://yaml.org/) and accept usual comments for this language.

The order of the columns in the source file does not matter as to how and when you process them in the configuration file.

You can find an example of configuration file in the source code ([samples directory](https://github.com/Sylordis/csv-reorganiser/tree/main/csv-reorganiser-app/src/test/resources/samples)).

# Configuration file structure

The root of every configuration file has to be the keyword `reorg` and under that a `structure` entry. The latter will contain different values which will contain the different columns, entries and format of those entries.

**Basic configuration file structure:**
```yaml
reorg:
  [header]
  structure:
    [operations]
```

## Header

Its purpose is to specify which engine is used and many in the future will serve other means.

**Header:**
```yaml
header:
  engine: <engine>
```

| Parameter | value |  description |
| --- | --- | --- |
| `engine` | `hyde` or `chess` | Specifies the engine to be used. By default, the Hyde engine will be used if not specified. |

## Engines

The structure is different according to which engine you are using:

* [Hyde](Hyde-engine) (latest)
* [Chess](Chess-engine) (old)

**Note:** Comment is automatically generated upon file generation with the timestamp of the beginning of the operation with format `dd/mm/yyyy, hh:mm`.
