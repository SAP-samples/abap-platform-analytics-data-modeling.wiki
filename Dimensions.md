/DMO/ANA_C_DIM_TXT
This query shows how to switch on text for dimension values in the
default layout
Convenient way - use annotation @UI.textArrangement for the 
  // dimension field 
  // at runtime the default text field from the text view 
  // derived via foreign-key and text associactions of the 
  // underlaying analytical model (cube-view)

/DMO/ANA_C_DIM_ATTR
The query shows how display attributess are handled. The attributes, in this case DepartureTime and ArrivalTime are only displayed together with the dimension (ConnectionID).
Display attributes can neiter be used for grouping nor for filtering.

/DMO/ANA_C_DIM_ATTR_TXT
This query shows how to switch on display attributes in the default layout.
The text arrangment can be done in the standard way
Display attributes can't be used for slice&dice at runtime. These will be displayed
when the dimension field to which these belong are assigned to rows or
columns.

/DMO/ANA_C_DIM_HIER
This query shows how to add a display hierarchy to the default layout

/DMO/ANA_C_DIM_UDH
This query shows how to switch on the row-property to show the data
in a hierarchical (sometimes it is called "compact") way by
default. 
The levels of the hierarchy are defined by the order of dimensions 
assigned to the rows-axis.
The feature with a similar annotation is available for the column-axis.
Note that by default the totals position is at the bottom. This means the hierachy nodes expand upwards (on row level).
The position of the totals can be changed with annotation @Analytis.settings.rows.totalsLocation or @Analytis.settings.columns.totalsLocation.

/DMO/ANA_C_DIM_Unbooked
This query shows how to "fill up" the drill down of a dimension with values from values from
the dimension which are not part of the query result
This is usefull for example:
- With special filters there is not data available for all month of a query but a chart is
  needed which shows all month
- The business user is interesed e.g. in products which were not sold.
