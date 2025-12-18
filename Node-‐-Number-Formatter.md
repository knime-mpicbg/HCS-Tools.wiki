# Note: Currently under active development!

* this template is not complete but should give an idea how to structure a node desription page
* general note: we need to try to follow the design of KNIME nodes (naming conventions etc.)  
list of KNIME nodes with new UI (2025-09): /Volumes/tds/software+tools/Knime/Development/development_material/AJ_dev/_temp_newUINodes.csv

_DEV: {comment relevant only for implementation not for documentation_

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
* **autoguess from domain values** If domain values are available, the number of leading characters can be set automatically (only for decimal notation)  
_DEV: depending on minimum and maximum values, the number of leading characters is calculated

## Advanced

* **Column to format:** Choose the column containing numbers to format.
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