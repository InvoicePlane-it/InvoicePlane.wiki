When a new invoice or quote is created, InvoicePlane uses invoice groups to determine the next invoice or quote number and how it should be structured. InvoicePlane comes with two default invoice groups - Invoice Default and Quote Default. Both groups will generate simple incremental ID's starting at the number 1, but the Quote Default will be prefixed with "QUO".

These default groups can be customized and any number of new groups can be created. Each group has a number of options:

**Prefix**

The Prefix can be a custom alpha-numeric identifier which is prefixed to each ID.

===

**Next ID**

The Next ID is used to determine the next ID in the series.

===

**Left Pad**

Left Pad can be used to left pad the ID with a specified number of zeros.

===

**Year Prefix**

Year Prefix can be used to prefix the ID with the year (yyyy).

===

**Month Prefix**

Month Prefix can be used to prefix the ID with the month (mm).