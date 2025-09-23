# Description

This node expects a string input column containing well positions. Expected well position format:
   
* row position may be one or two letters
* column position may be one or two numbers
* supports plate formats up to 1536 well plates
        		
Examples: E01, c7, AE12    
        		
Two new columns will be created containing the plate row identifier and plate column identifier respectively.

_DEV: Well pattern to match `([a-zA-Z]{1,2})(\\d{1,2})`_

# Icon (needs clarification)

![icon](https://github.com/knime-mpicbg/HCS-Tools/blob/hcstools_to_modern_ui/de.mpicbg.knime.hcs.base/src/de/mpicbg/knime/hcs/base/nodes/layout/ConvertPlateRows.png)
Comment: this is link to old icon

# Category (proposal, needs clarification)

`/HCS Tools/Plate Layout`

# Ports

* **Input table:** Table with column containing well position to split
* **Output table:** Table with additional columns of plate row and plate column identifier

# Options

* **Well Position:** Choose the column containing the well position to split  
_DEV: The first string column matching `.*[Ww]ell.*` will be preselected, the first string column otherwise_
* **Delete source column:** If checked, the well position column will be removed from the table
* **Position of output columns:** New columns can be either appended to the end of the table or inserted after the well position column (default)
  * **End of the table:** Appends the new columns
  * (Default) **Behind well position column:** New columns will be placed next to the well position column
* **Conversion settings (plate row index):** If unchecked, the row index will be numeric
  * **Keep row letter:** Returns the row index as letter
  * (Default) **Convert row letter to number:** Return the row index as number
* **Output columns** New columns may get default names or custom names may be set
  * (Default) **Keep default:** Output columns will be named 'plateRow' and 'plateColumn' respectively  
_DEV: If column names already present, new columns will get typical KNIME suffix like `(#1)`_
  * **Rename:** Give custom names to outputput columns
    * (Optional) **Column name (plate row index)** Choose a name for the column containing the plate row identifier
    * (Optional) **Column name (plate column index)** Choose a name for the column containing the plate column identifier

# Execute
* **Missing Value Handling:** will result in missing values (no warning)
* **Cell content does not match well pattern:** see [Open Questions](#Open_Questions)

# Open Questions / Issues

* **Cell content does not match well pattern:**  
  1. AJ: do we want an option 'fail on error' which (if selected) makes the node fail?
  * MS: fine with that, but if too complex, without is fine as well. Default is 'fail on error', then upon failing, this can be set to 'false'
  2. AJ: if not failing it would be nice to create a warning summary reporting on failing content. output would then be missing values. At the moment this is not possible.
  * MS: agree, but id not possible for now we have to live with that
* **Category**  
 AJ:  ~~I don't like the category `util`.~~ (sorry, it is already `Utilities`) Shall we still rename it? 
  * MS: totally agree
  * AJ: proposal: 'Plate Layout'