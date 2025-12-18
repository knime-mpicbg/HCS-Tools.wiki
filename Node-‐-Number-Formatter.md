# Description

This node applies formatting rules to numbers. The input column may be numeric or String. Cell content which can be recognized as numbers will be formatted.

Numbers can be formatted either with decimal notation or with scientific notation. To increase readability digit grouping can be applied. Additionally it's possible to set output width by adding leading characters and/or restricting the numbers of decimals.

**Possible Outputs:**

| **Input** | Output 1 | Ouput 2 | Output 3
|------|-------|----|----|
|0.5 | 001 | 00.50 € | +5.0E-1
| 7.11 | 007 | 07.11 € | +7.1E+0
| -99.9 | -100| -99.90 € | -1.0E+2


# Icon

![icon](https://github.com/knime-mpicbg/HCS-Tools/blob/hcstools_to_modern_ui/de.mpicbg.knime.hcs2.base/src/de/mpicbg/knime/hcs2/base/node/preproc/numberformatter/NumberFormatterIcon.png)

# Category

`Community Nodes > HCS-Tools > Manipulation > Column > Convert & Replace`

# Ports

* **Input table:** The input table containing numeric values to format.
* **Output table:** Input table with formatted numbers
(either as an replacement of the input column or as additional column)

# Options

* **Column to format:** Choose the column containing numbers to format.  
_DEV: The first compatible column will be preselected (String / numeric)_
* **Notation:** Numbers can be formatted either using decimal notation or scientific notation.
  * (Default) **decimal:** Formatting with interger part, grouping separator, decimal separator and fractional part. E.g. 78,016.0078
  * **scientific:** Formatting with coeffcient m and exponent n, with m times ten raised to the power of n. . E.g. 7.80160078E4
* **Thousands Separator:** If selected, choose a separator character used for digit grouping. Otherwise, no digit grouping is applied  
_DEV: Only available for decimal notation. Choose from full stop, comma (default), thin space and apostrophe._
* **Exponent:** Select which notation should be used  
_DEV: Only available for scientifc notation. Choose from 'E' (default), 'e', 'x10^' and '× 10' (with exponent s superscript)_
* **Decimal Separator:** Select a character which should be used as decimal separator  
_DEV: Choose from full stop (default), comma_
* **Restrict number of decimal places:** If selected, numbers are rounded to a given number of decimals (choose 0 for represenation as whole number). Otherwise, numbers are formatted with full precision.
* **Add leading characters:** If selected, leading characters will be added.
* **Leading character:** Choose the leading character which should be used.  
_DEV: Choose from zero, space and underscore_
* **Autoguess from domain values** If domain values are available, the number of leading characters can be set automatically (only for decimal notation)  
_DEV: depending on minimum and maximum values, the number of leading characters is calculated_
* **Number of leading characters** Sets a fixed number of digits left from the decimal separator. If the actual number requires less digits, leading characters are added. If the number requires more digits this setting is ignored.
* **Add sign for positive numbers:** If selected, numbers >= 0 will get the selected sign character (also applies to positive exponents)
_DEV: Choose from '+' (default) or space.
* **Add unit:** If selected, a unit will be added.
* **Location:** Choose if the unit should be placed as prefix or suffix
  * **Before:** Unit as prefix
  * (Default) **After:** Unit as suffix

## Advanced

* **Output Mode:** Node output can either replace the input column or a new column is appended
  * (Default) **Replace:** Replace the input columns with node output (column data type might change)
  * **Append:** Append a new column with node output
* **Output Column Name:** Name of the created output column. Only available if output mode is `Append`.

# Execute
* **Missing Value Handling:** will result in missing values (no warning)
* **Cell content does not represent a number:** will result in missing values (no warning)
* **Special cell content**
  * **+/- Infinity:** will result in +/-∞
  * **NaN:** will stay NaN

# Open Questions / Issues

* AJ: collection of ideas:
  * note: domain values will not change after filtering though table might not contain certain values anymore!
  * do we want the option to add a unit (issue [#100](https://github.com/knime-mpicbg/HCS-Tools/issues/100))
    * yes! (as prefix or suffix!)
  * do we want to support scientific format? (issue [#101](https://github.com/knime-mpicbg/HCS-Tools/issues/101)) and if yes, do we want to limit to sortable results only (which is complicated and only possible in certain number ranges, depending on the output format)
    * node does not need to produce sortable strings only
    * we will add the scientific format
  * do we want to allow multiple columns by providing settings for a single column but allow to add more than one? (like unit converter)
    * yes? no - node settings are rather complex for a single column