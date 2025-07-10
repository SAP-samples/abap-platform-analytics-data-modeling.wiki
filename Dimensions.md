# Text for Dimensions
The query **/DMO/ANA_C_DIM_TXT** shows how to switch on text for dimension values in the
default layout
Convenient way - use annotation @UI.textArrangement for the 
  // dimension field 
  // at runtime the default text field from the text view 
  // derived via foreign-key and text associactions of the 
  // underlaying analytical model (cube-view)

# Display Attributes
The query **/DMO/ANA_C_DIM_ATTR** shows how display attributes are handled. The attributes, in this case DepartureTime and ArrivalTime are only displayed together with the dimension (ConnectionID).
Display attributes can neither be used for grouping nor for filtering.

# Display Attributes in Default Layout
The query **/DMO/ANA_C_DIM_ATTR_TXT** shows how to switch on display attributes in the default layout.
The text arrangment can be done in the standard way
Display attributes can't be used for slice&dice at runtime. These will be displayed
when the dimension field to which these belong are assigned to rows or
columns.

# Hierarchies in Default Layout
The query **/DMO/ANA_C_DIM_HIER** shows how to add a display hierarchy to the default layout

# Hierarchical Display
The query **/DMO/ANA_C_DIM_UDH** shows how to switch on the row-property to show the data
in a hierarchical (sometimes it is called "compact") way by
default. 
The levels of the hierarchy are defined by the order of dimensions 
assigned to the rows-axis.
The feature with a similar annotation is available for the column-axis.
Note that by default the totals position is at the bottom. This means the hierachy nodes expand upwards (on row level).
The position of the totals can be changed with annotation @Analytis.settings.rows.totalsLocation or @Analytis.settings.columns.totalsLocation.

# Handling Missing Values in Drilldown
The query **/DMO/ANA_C_DIM_Unbooked** shows how to "fill up" the drill down of a dimension with values from values from
the dimension which are not part of the query result
This is usefull for example:
- With special filters there is not data available for all month of a query but a chart is
  needed which shows all month
- The business user is interested e.g. in products which were not sold.
