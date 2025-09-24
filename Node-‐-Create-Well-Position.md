# NOTE: Under active documentation!

* general note: we need to try to follow the design of KNIME nodes (naming conventions etc.)  
list of KNIME nodes with new UI (2025-09): /Volumes/tds/software+tools/Knime/Development/development_material/AJ_dev/_temp_newUINodes.csv

_DEV: {comment relevant only for implementation not for documentation}_

# Description

The node creates a new string column with the well position, given two input columns with the plate row (numeric or alphabetic) and plate column (numeric) information. 

| plateRow  | plateColumn | Well Position | 
| ----- | -------- | -------|
| 1 | 1 | A1|
| 27 | 27 | AA27 |
| a | 1 | A1 |

This node supports well plates up to 1536 wells.
 

# Icon

![icon]({link to icon})

# Category

`HCS Tools/Utilities`

# Ports

* **Input table:** Table with plate row and plate column information 
* **Output table:** Input table with additional 'Well Position' column

# Options

* **Plate row:** string or numeric column  
_DEV: should preselect `plateRow` or something with `row` if available_
* **Plate column:** numeric column  
_DEV: should preselect `plateColumn` or something with `column` if available_
* **Name of the well position column:** Column name of the result column containing the well position  
(Default: `Well Position`)
* **Position of output column:** New column can be either appended to the end of the table or inserted after the plate row/ plate columns position columns (default)
  * **End of the table:** Appends the new column
  * (Default) **Behind plate row / plate column position columns:** New column will be placed next to the plate row / plate column position columns
* **Use sortable format:** If checked, well position will become alphabetical sortable like A01, A02, A13 (default?)
* **Delete source columns:** If checked, the plate row / plate column position columns will be removed from the table (default?)

# Execute
* **Missing Value Handling:** {description}

# Open Questions / Issues

* **data type of plateColumn (plateRow in case of numeric)**  
  only integer?