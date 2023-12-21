## User facing messages must be translated
To ensure that it appears to the user as translated, all strings and text that are intended for users must be wrapped in the __("") function in JavaScript and the _("") function in Python.

## Break functions/methods more than 10 lines of code
Ten lines are often appropriate to divide a long function into parts, as long functions are difficult to read and debug. Smaller functions are simple to examine and read. 
To avoid passing the same arguments via each function individually, you can turn a collection of functions into a class.
