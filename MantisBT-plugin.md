MantisBT plugin
***************

To ensure a similar functionality as the reporter-bugzilla is necessary to create two plugins to the MantisBT:

    1) Add custom fields (abrt_hash and URL)
    2) Add SOAP API method for searching within MantisBT issues by specified parameters

Ad 1

This MantisBT plugin add two custom field that are necessary to ensure proper functionality of reporter-       mantisbt. It must be simple to add another cunstom field.

Ad 2

This MantisBT plugin add SOAP API method. In the case the plugin 1 is not installed the search method provides searching through all the standard MantisBT's fields. In the case the plugin 1 is installed it is possible to search also by those added custom fields. 

For inspiration see:
  https://www.mantisbt.org/forums/viewtopic.php?f=4&t=4666&p=12038&hilit=soap+search#p12038
