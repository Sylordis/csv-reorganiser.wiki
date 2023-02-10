# Concatenation

**Configuration name:** `concat`

*Concat* takes sources in multiple columns and constants to concatenate them together.
Every provided value will be first searched for as a column, then taken as constant if this last
one doesn't exist.
 
```yaml
column: <column-name>
operation:
  type: concat
  values:
    - <value>
    - <value>
    - ...
```

Shortcut:
```yaml
column: <column-name>
concat:
    - <value>
    - <value>
    - ...
```

| Property | type | required? | description |
| --- | --- | --- | --- |
| `values` | List | y | List of columns to take values from and/or constants strings  |

# Get

**Configuration name:** `get`

*Get* operation simply takes the full content of a column. If the source column does not exist, an error will be raised.
 
```yaml
column: <column-name>
operation:
  type: get
  source: <source>
```

Shortcut:
```yaml
column: <column-name>
source: <source>
```

| Property | type | required? | description |
| --- | --- | --- | --- |
| `source` | String | y | Name of the column to get the value from |

# Regular Expression Replacement

**Configuration name:** `regreplace`

*Regular expression Replacement* operation takes the content of a column from the source
file and performs a regular expression replacement. This regular expression must be have a Java
regex syntax based on Pattern Java class. If the source column does not exist, an error will be
raised. The base string will be returned if the pattern cannot be found.
 
```yaml
column: <column-name>
operation:
  type: regreplace
  source: <source>
  pattern: <pattern>
  replace: <replace>
```

| Property | type | required? | description |
| --- | --- | --- | --- |
| `source` | String | y | Column of the source file to take the content from |
| `pattern` | String | y | Pattern to look for in the content |
| `replace` | String | y | Replacement for the pattern |

# Substring

**Configuration name:** `substring`

*Substring* operation does a literal substring on a value. If the end index is too long compared to
the word or not provided, the substring will be done from the start index up the end of the word.<br/>
This operation does not fail and only returns an empty string if:
* The source is empty
* The start index is out of bounds
It will however if the end index is set and lower than the start index.
 
```yaml
column: <column-name>
operation:
  type: substring
  source: <source>
  start: <start>
  end: <end>
```

| Property | type | required? | description |
| --- | --- | --- | --- |
| `source` | String | y | Column of the source file to take the content from |
| `start` | int | y | Start index of the substring |
| `end` | int | n | End index of the substring, leave not set for until the end of the text |

# Value

**Configuration name:** `value`

*Value* operation outputs a static value. This operation does not need any content from
source file in operation to output its content.
 
```yaml
column: <column-name>
operation:
  type: value
  value: <value>
```

Shortcut:
```yaml
column: <column-name>
value: <value>
```

| Property | type | required? | description |
| --- | --- | --- | --- |
| `value` | String | y | Constant value to output |