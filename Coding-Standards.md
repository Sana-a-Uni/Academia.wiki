## User facing messages must be translated
To ensure that it appears to the user as translated, all strings and text that are intended for users must be wrapped in the __("") function in JavaScript and the _("") function in Python.

## Break functions/methods more than 10 lines of code
Ten lines are often appropriate to divide a long function into parts, as long functions are difficult to read and debug. Smaller functions are simple to examine and read. 
To avoid passing the same arguments via each function individually, you can turn a collection of functions into a class.

As Steve Mcconnell and Bob Martin say (two pretty good references on coding best practices), a method should do one thing and only one thing. However many lines of code it takes to do that one thing is how many lines it should have. If that "one thing" can be broken into smaller things, each of those should have a method. Good clues your method is doing more than one thing:

* More than one level of indention in a method (indicates too many logic branches to only be doing one thing).
* "Paragraph Breaks" - whitespace between logical groups of code indicate the method is doing more than one thing.

[Reference](https://stackoverflow.com/questions/611304/how-many-lines-of-code-should-a-function-procedure-method-have)

## Use simple indenting
The indentation must be consistent whether you are writing Javascript or Python. Multi-line strings or expressions must also be consistently indented, not hanging like a beehive at the end of the line. We just think the code looks a lot more stable that way.

## Make your SQLs injection proof
In direct SQL query, don't use .format to replace strings. Example `frappe.db.sql('select age from tabUser where name='{}'.format(user))` is wrong. It should be `frappe.db.sql('select age from tabUser where name=%s', user)`

## Use simple structures
Code must be easy to read, so don't try clubbing multiple conditions in one line and make it complex. If you have a line that has multiple AND or OR, break it up into multiple conditions.

## Function sequence
If you have multiple functions in a file, the calling function should be on the top and the called functions should be below. Check the example below:


```
def fa():
  fb()
  fc()

def fb():
  pass

def fc():
  pass
```
## All business logic must be API friendly and must be implemented in Server Side (Python)

If you are implementing business logic like calculations or setting a value based on another, then it must be implemented in the Python controller along with the JS controller. The reason is that when documents are posted via REST API, then only the server side code is executed.

## Commit Messages

Commit messages must follow the conventional commit specifications ([https://www.conventionalcommits.org/en/v1.0.0-beta.2/](https://www.conventionalcommits.org/en/v1.0.0-beta.2/))

## Code Comments
While we believe that code should be written in a self-explanatory way, comments will go a long way in expressing "why" the code is written in a particular manner.

We don't expect heavily commented code, but some explanation of what a method does is required. [Read this post](http://antirez.com/news/124) on why code commenting is important.

## Avoid using Deprecated API
The API used in the pull request must be the latest recommended methods and usage of globals like cur_frm must be avoided.

Examples:

* `$c_obj()`
* `cur_frm`
* `get_query`
* `add_fetch`