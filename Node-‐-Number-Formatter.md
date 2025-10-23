# Note: Currently under active development!

* this template is not complete but should give an idea how to structure a node desription page
* general note: we need to try to follow the design of KNIME nodes (naming conventions etc.)  
list of KNIME nodes with new UI (2025-09): /Volumes/tds/software+tools/Knime/Development/development_material/AJ_dev/_temp_newUINodes.csv

_DEV: {comment relevant only for implementation not for documentation_

# Description

{node description} 

# Icon

![icon]({link to icon})

# Category

`Community Nodes > HCS-Tools > {category path}`

# Ports

* **Input table:** {description of input table}
* **Output table:** {description of output table}

# Options

* **{Choice Option}:** {description of this option}
  * **{Choice 1}:** {description of this option}
  * (Default) **{Choice 2}:** {description of this option}

## Advanced

* **{Enable advanced option}:** {description of this option}
  * (Optional) **{Option}** {description of this option}

# Execute
* **Missing Value Handling:** {description}

# Open Questions / Issues

* AJ: collection of ideas:
  * note: domain values will not change after filtering though table might not contain certain values anymore!
  * do we want the option to add a unit (issue [#100](https://github.com/knime-mpicbg/HCS-Tools/issues/100))
    * yes! (as prefix or suffix!)
  * do we want to support scientific format? (issue [#101](https://github.com/knime-mpicbg/HCS-Tools/issues/101)) and if yes, do we want to limit to sortable results only (which is complicated and only possible in certain number ranges, depending on the output format)
    * node does not need to produce sortable strings only
    * we will add the scientific format
  * do we want to allow multiple columns by providing settings for a single column but allow to add more than one? (like unit converter)
    * yes

* necessary options
  * single column selection (string or numeric)
  * decimal places (limit - yes or no (default))
  * decimal separator (dot or comma) / thousand separator (dot, comma, whitespace, single quotation mark) 
    * default dot and comma!, default from system locale? (no, if this would be more practical, we could implement it later as default)
    * should not be equal!
  * leading character (yes / no)
     * if yes, which one (underscore, whitespace or zero (default))
     * if yes, choose number of leading characters, default set by domain values if available (min/max or nominal domain values)
  * how to handle NaN and +-Infinity
    * Infinity can be shown as +- Infinity character
  * advanced settings
    * append or replace (default)
    * if append -> set new column name