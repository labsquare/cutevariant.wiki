*Not complete, will finish tomorrow*

This is the proposal for implementing a simplified filter plugin, more limited but also much more intuitive for new users than the currently available plugin. It won't necessarily replace the current plugin.

# User interface

(TODO : draw some basic graphics)
The widget contains filter categories which themselves contain filter items. Each filter item is linked to a field of the variant view, has a title (not necessarily the same as the name of the column although the name of the column should be shown in a tooltip) and a control adapted to correctly set a filter on the field. For instance : 
* a float field (such as allele frequency) could present a double ended slider to set a minimum and a maximum 
* a text field with many values (such a the gene symbol) could present a free text field with autocompletion populated with the possible values of the field

All selected filters are applied additively (with ANDs). Each filter should have a reset button. There should also be a button to reset all filters.

# Code structure 

## Controllers

Each type of filter item is a Controller class (for instance : a double-ended slider, a dropdown list...), which implements the behavior . 


Stock controllers should probably be intended to filter on only one field at a time. Filtering on multiple columns could be implemented either by rewriting the logic of an existing controller or by writing a completely custom controller.

TBD

# Specific controllers to implement

TBD