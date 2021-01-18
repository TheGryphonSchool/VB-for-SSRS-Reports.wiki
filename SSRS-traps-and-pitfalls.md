# SSRS traps and pitfalls

## 1. The blank multi-value parameter problem
Here’s a common use case:

You want to filter from your query any results that match a multi-value
parameter, where that parameter’s values are drawn from a dataset. Now, your
business logic would allow for the parameter to contain no values. But, SSRS
does _not_ allow this. You get this error:
>    The '[ParameterName]' parameter is missing a value

You might think that clicking `Allow null values` in the General properties of
the parameter would solve this problem. But even if that made sense, it’s not
permitted. What gives, Microsoft!

After fiddling around with elaborate but fruitless approaches using VB, I
concluded that the best approach is a fairly dumb one...

### The solution (1)
In short: ensure something is always returned from the dataset that feeds your
(otherwise) nullable parameter.

You’ll have to be a little careful in setting this up. You want to change your
filter so that either your original conditions are satisfied, or a new condition
is satisfied. The new condition must select values (ideally just one value) that
could not possibly be in the downstream dataset – the one you’re using the
nullable parameter to filter.

For parameters fed by a Lookup Table, I recomment adding a row with values like
"AlwaysInclude", "SoThat", "Parameters", "AreNever" and "Empty!". That way you
can include these in the dataset that feeds your parameter, and then filter them
out of the downstream dataset that looks-up to that parameter.

## 2. The non-unique parameter value problem
SSRS expects the _values_ stored in a parameter to be unique. The labels _can_ contain
duplicates, however.

Say you have a small dataset like this:
| DS label | DS value |
| :------- | -------: |
|    "A"   |     1    |
|    "B"   |     2    |
|    "C"   |     1    |

You create a parameter that gets its values from the dataset's `DS value` field
and its labels from the `DS label` field. Frustratingly, your parameter will
look like this:
|  Label  | Value |
| :------ | ----: |
|   "A"   |   1   |
|   "B"   |   2   |
|"_**A**_"|   1   |

Because position 3 has the same value (1) as position 1, SSRS effectively
assumes that it has the same label also, so a "C" becomes an "A".

### The solution (2)
Ensure that every dataset you base a parameter on has at least one field that
certainly has unique values (at least for all the rows you care about). Make
sure to have this field feed the parameter's _Values_ (not its Labels).

Note two things about this solution:
* You can use parameters' Labels instead of Values in expressions by changing
the automatic `Parameters!Foo.Value` to `Parameters!Foo.Label`
* While parameter Values take whatever type you select in their properties
dialogue box, Lablels are _always_ Strings.

## 3. Visible-Hidden-Visible parameter cascades
This problem seems to be an SSRS bug rather than a design choice. Say you have
a parameter cascade like the following:
```
Dataset1
    |
    V
Param1(visible) --> Dataset2
                       |
                       V
                 Param2(hidden) --> Dataset3
                                        |
                                        V
                                Param3(visible)
```

When the user changes `Param1`, SSRS re-evaluates `Dataset2`, then `Param2`.
It ought to then re-evaluate `Dataset3` and `Param3`, but it seems that once one
hidden parameter has been re-evaluated, the engine ignores any visible
parameters further downstream, and they don't get updated.

### The solution (3)
You can avoid this problem by creating a direct dependency between the visible
parameters. In this example, you would give `Dataset3` a query filter based on
the value of the `Param1`. The filter doesn’t have to be meaningful though; so
you should make it something vacuously true in the circumstances, like
`Parameters!Param1.Value(0) <> 0`.

## 4. Losing line-breaks in expressions
Line-breaks can make your life easier when formatting long expressions.
Unfortunately, SSRS seems to lose them whenever a report is closed and reopened
– leaving you with a jumbled mess. This is annoying, but it’s also dangerous;
if a line break is all that separates two parts of an expression, and then that
line-break disappears… enough said.

### The solution (4)
There _is_ a work-around. But first, a PSA: if you insist on using line-breaks
(which I do!), make sure you adopt the convention of putting at least one space
at the start of every new line. Don't put spaces at the end! You won’t notice
if you forget them at the end.

The work-around is to just copy and paste the text into any text editor, and
then copy that and paste it back into the expression builder. The line-breaks
will disappear again when you close the file, but you'll have them while you
need them.

Incidentally: when you’re working on a long expression, it’s a good idea to
rubber-duck-debug it in an IDE (such as VSCode) that has VB syntax
highlighting. This can help you catch syntax errors like unmatched brackets.

## 5. Pad with em-spaces (in the parameter panel)
Sometimes for cosmetic reasons you want to add a little white space on one or
both sides of some text that appears in a report. I find this is especially
common in the parameter panel, because the length of the parameter labels in
the first row of the panel determine the widths of their respective columns,
meaning that any longer-labelled, lower parameters get obscenely line-broken.

Unfortunately when the report is rendered to HTML to appear in a widget, any
spaces you add as padding are removed.

### The solution (5)
Use [em-spaces](https://www.fileformat.info/info/unicode/char/2003/index.htm)
instead of regular spaces. You can type an em-space on Windows with `Alt+2003`.

## 6. Global variables and the Singleton Pattern
SSRS has a lovely habit of losing variables with global scope. This often
happens when the user flicks between pages in the report and things are
re-evaluated. This means that relying on a globally-scoped object to keep its
state is usually a bad idea. There is a work-around though:

### The solution (6)
A functionally identical alternative that doesn’t break, is to avoid accessing
the object directly from the report, but instead to use a function to mediate
access to it. The mediator function's should also accept the values needed to
recreate the global object in case it has disappeared, and your expressions
should always pass these to the function when it is called.

If the object is of a user-defined class, consider implementing the class using
[the singleton pattern](https://stackoverflow.com/a/12925169).