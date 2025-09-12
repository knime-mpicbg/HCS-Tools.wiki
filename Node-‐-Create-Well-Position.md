# NOTE: Under active documentation!

* general note: we need to try to follow the design of KNIME nodes (naming conventions etc.)  
list of KNIME nodes with new UI (2025-09): /Volumes/tds/software+tools/Knime/Development/development_material/AJ_dev/_temp_newUINodes.csv

_DEV: {comment relevant only for implementation not for documentation_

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
* **Output table:** Input table with 'Well Position' column appended

# Options

* **{Choice Option}:** {description of this option}
  * **{Choice 1}:** {description of this option}
  * (Default) **{Choice 2}:** {description of this option}
* **{Enable advanced option}:** {description of this option}
  * (Optional) **{Option}** {description of this option}

# Execute
* **Missing Value Handling:** {description}

# Open Questions / Issues

* **{Question}**  
  {description}