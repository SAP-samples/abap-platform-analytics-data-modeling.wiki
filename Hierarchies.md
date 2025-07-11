# Time Dependent Hierarchy
The query /DMO/ANA_C_HIE_DIR_KEYDATE uses hierarchies, which are only valid in a certain period in time (the hierarchy directory has a validity interval). In this case a key-date (here a parameter)
is needed for specifying a hierarchy.

# Time Dependent Hierarchy with Key Date
The query /DMO/ANA_C_HIE_KEYDATE uses hierarchies, which structures depend on validity intervals. The hierarchy view has a DateFrom and DateTo parameter. 
Both parameters must be filled with the same value. Allowed are parameters, $session.user_date or system_date, or a fixed date (literal). 
The hierarchy structure is determined by intersecting the validity intervals with the date (available at runtime).

# Time Dependent Hierarchy with temporal Join
The query /DMO/ANA_C_HIE_TEMPJOIN uses hierarchies, which structures depend on validity intervals. The hierarchy view has a DateFrom and DateTo parameter.
The data of the cube should be assigned to the leaves which was valid at the time of the data record (temporal join).
In this case the DateFrom parameter of the hierarchy view must be filled with the initial date and the DateTo parameter with the max date.
In addition, a rule is needed that describes how to derive a date from the data of the cube. This rule is defined by using the annotation AnalyticsDetails.query.temporalJoin.
This query derives the first day of the time element FlightYearMonth of the cube.
