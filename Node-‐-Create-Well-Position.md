# NOTE: Under active documentation!

* general note: we need to try to follow the design of KNIME nodes (naming conventions etc.)  
list of KNIME nodes with new UI (2025-09): /Volumes/tds/software+tools/Knime/Development/development_material/AJ_dev/_temp_newUINodes.csv

_DEV: {comment relevant only for implementation not for documentation}_

# Description

Creates a well position based on tow input columns providing identifiers for plate row and plate column

*   row position may be numeric or up to two letters
*   column position has to be numeric
*   supports plate formats up to 1536 well plates

Examples:

| plateRow (input) | plateColumn (input) | Well Position (output) |
| --- | --- | --- |
| 1   | 1   | A1  |
| 27  | 27  | AA27 |
| a   | 1   | A1  |
 

# Icon

![icon]({link to icon})

# Category

`HCS Tools/Plate Layout`

# Ports

* **Input table:** Table with columns containing plate row and plate column identifier 
* **Output table:** Table with additional column containing the well position

# Options

* **Plate Row Identifier:** Choose the column containing the plate row indentifier  
_DEV: numeric or String; should preselect `plateRow` or something with `row` if available_
* **Plate Column Identifier:** Choose the column containing the plate column indentifier  
_DEV: numeric; should preselect `plateColumn` or something with `column` if available_
* **Output column name:** Choose a name for the output column containing the well position  
(Default: `Well Position`)
* **Position of output column:** New column can be either appended to the end of the table or inserted after the plate row/ plate columns position columns (default)
  * **End of the table:** Appends the new column
  * (Default) **Behind plate row / plate column position columns:** New column will be placed next to the plate row / plate column position columns
* **Use sortable format:** If checked, well position will become alphabetical sortable like A01, A02, A13 (default?)
* **Delete source columns:** If checked, the plate row / plate column position columns will be removed from the table (default?)

# Execute
* **Missing Value Handling:** will result in missing values (no warning)
* **Plate row or plate column identifier are not valid:** will result in missing values, though it would be nice to get a warning. (not possible for now)
_DEV: not valid: NAN / Infinite / double not representing an integer / not representing a valid position in a 1536 plate format_

# Open Questions / Issues

* **data type of plateColumn (plateRow in case of numeric)**  
  only integer?
* **sortable format:**
  * Note: resulting wel position can only become sortable if the domain information is available!
  * sortable means 
    * leading space **only if** A-Z exceeded
    * **always** leading 0 for plate column 1-9