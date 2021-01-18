# Example usage
This page gives some trivial examples of how and why you might want to use the
library. For full details on its usage, consult the
[[API reference|API-Reference]].

## Words of warning
There are two problems you're likely to run into if you're passing a lot of data
between parameters. You should read about them before you dive into using the
library:
* [[The blank multi-value parameter problem|SSRS-traps-and-pitfalls#1-the-blank-multi-value-parameter-problem]]
* [[The non-unique parameter value problem|SSRS-traps-and-pitfalls#2-the-non-unique-parameter-value-problem]]

## Rationale
Most of the tools are designed to enable SSRS reports to 'join' parameters, in
the same way that you might join tables if SQL were available to you. SSRS
expects you to solve these problems in the report body, using the SSRS
functions
[`Lookup`](https://docs.microsoft.com/en-us/sql/reporting-services/report-design/report-builder-functions-lookup-function?view=sql-server-ver15)
and
[`LookupSet`.](https://docs.microsoft.com/en-us/sql/reporting-services/report-design/report-builder-functions-lookupset-function?view=sql-server-ver15).
But these standard tools have serious shortcomings:
* Native lookups cannot be chained (except using
[this very limiting workaround](#chaining-look-ups-natively))
* The dataset on which a report item (e.g. tablix) is based cannot rely on
native lookups in its evaluation (nor can any of the datasets from which it
cascades
* You cannot filter data based on the result of a native lookup
* Native lookups only find matches based on exact equality (although the objects
compared can both be evaluated from expressions)
* Native lookups are _slow_. Especially in cases with many-to-one relationships

## 1. Looking-up data from another dataset
In the simplest case, you might have a tablix based on the dataset `Main`,
which has a cell whose expression uses the native `Lookup` function, retrieving
data from the `Parent` dataset.
e.g.:
> `=Lookup(Fields.HaveHere.Value, Fields.SoughtThere.Value, Fields.ReturnFromThere.Value, "Parent")`

We can represent this with: `Main -> Parent`. Where `->` represents 'looks-up'

You can move this lookup out of the report body by creating a parameter – say,
`ParentParam` – based on `Parent`, whose:
* Values are the from `Fields.SoughtThere.Value`
* Labels are from `Fields.ReturnFromThere.Value`
Now in the dataset `Main` you can create a calculated field with the expression:
> `=Code.LookupParam("Value", Fields.HaveHere.Value, Parameters.ParentParam)`

This change doesn't make any difference to the current functionality, but it
gives you flexibility to do more complex things (as the following sections
discuss), which would have been impossible using native lookups.

## 2. Chaining look-ups
Now imagine you want the data in your `Main` dataset to look-up some data in
another dataset, `GrandParent`. But `Main` doesn't contain the field it needs
to search `GrandParent` for a match; `Parent` does. So `Main` needs to look-up
from `Parent`, which needs to look-up from `GrandParent`. 

We can represent this with: `Main -> Parent -> GrandParent`

### Chaining look-ups natively
SSRS tries to prevent you using native look-ups to accomplishing this. But you
_can_ work around this by storing the result of `Main -> Parent` in a report
item in the same scope, (e.g. a cell in a hidden column in the tablix), and then
using the value of this item in the second `Lookup`, like so:
> `=Lookup(ReportItem.HiddenCell.Value, Fields.SoughtThere.Value, Fields.ReturnFromThere.Value, "GrandParent")`

Sometimes this isn't feasible, and it's _always_ slow.

### Chaining look-ups using the library
You can chain the libray look-up functions as many times as you like. You could
solve this problem by creating another paramater, `GrandParentParam`, whose
values and labels are the chosen similarly to the strategy used in
`ParentParam`.

We could solve this problem using a nested look-up evaluated in one expression:
```
=Code.LookupParam("Value",
                  Code.LookupParam("Value",
                                   Fields.HaveHere.Value,
                                   Parameters.GrandParentParam),
                  Parameters.ParentParam)
```

Or by storing the result of the `Parent -> GrandParent` look-up in a field in
the `Parent` dataset, and looking it up from from the `Main` dataset. This
approach would be preferable if the Parent-to-Main relationship was one-to-many,
or if the intermediate values were valuable for another reason.
