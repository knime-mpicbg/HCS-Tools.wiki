# Description

Converts plate row characters to numbers and vice versa. The node automatically detects the required direction of conversion based on the type of the selected source columns (numeric or alphabetic).
Row characters (e.g. B or C) will be replaced with their corresponding row number (e.g. 2 or 3) or vice versa.  
The output column can either replace the input column or it can be appended to the input table (advanced setting).

* row position may be numeric or up to two letters (case insensitive)
* supports plate formats up to 1536 well plates

Examples:

| plateRow (input / characters) | plateRow (output / numbers) | 
| --- | --- | 
| A   |  1  | 
| C   |  3  | 
| af  |  32 | 

_DEV: AJ - I'm fine with providing all columns as input which do have a string representation or are numeric (compatible to double). New column selection UI allows filtering by name. Open for discussion._

_DEV: Row pattern to match (string)`([a-zA-Z]{1,2})`_

# Icon

![icon](https://github.com/knime-mpicbg/HCS-Tools/blob/hcstools_to_modern_ui/de.mpicbg.knime.hcs2.base/src/de/mpicbg/knime/hcs2/base/node/layout/platerowconverter/PlateRowConverter.png)

# Category

`Community Nodes > HCS-Tools > Manipulation > Column > Convert & Replace`

# Ports

* **Input table:** Table with a column containing plate row identifiers
* **Output table:** Input table with converted plate row identifiers  
(either as an replacement of the input column or as additional column)

# Options

* **Plate Row Identifier:** Choose the column containing the plate row identifier row  
_DEV: numeric or String; should preselect `plateRow` or something with `row` if available_

## Advanced

* **Output Mode:** Node output can either replace the input column or a new column is appended
  * (Default)**`Replace`:** Replace the input columns with node output (column data type will change)
  * **`Append`:** Append a new column with node output
* **Output Column Name:** Name of the created output column. Only available if output mode is `Append`.


# Execute
* **Missing Value Handling:** will result in missing values (no warning)
* **Cell content does not match well pattern:** creates missing values silently [Open Questions](#Open_Questions)

# Open Questions / Issues

* **General GUI and function:**
  1. MS: Shall the GUI follow same appearance/functionality as Expand Well Position (a) or ....
    * AJ: yes
  2. MS: ... should it be possible to select multiple columns like it is implemented now (b)?
    * AJ: no
  3. MS: Should the node be able to convert doubles? I would say that is not neccessary and a bit odd implementation!?
    * AJ: I would be fine to allow double as data type but the value has to be an integer (e.g. `5.0`)

* **Cell content does not match well pattern:**  
  1. AJ: it would be nice to create a warning summary reporting on failing content. output would then be missing values. At the moment this is not possible!