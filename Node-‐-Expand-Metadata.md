# NOTE: Under active development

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

* **AJ - collection of ideas**
  * initial preference patterns should provide our barcode standards and named groups should contain standard names (e.g. (?<libraryPlateNumber>... -> cannot used underscore or whitespace in group names!!!)
  * do we only want barcode patterns? what about CV7000 image name patterns? -> 'Extract Metadata' node?
    * decision: 'Expand Metadata' node
  * should patterns be editable in the node?