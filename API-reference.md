# SSRSCode


<table>
<tbody>
<tr>
<td><a href="#arrays">Arrays</a></td>
<td><a href="#colourscale">ColourScale</a></td>
</tr>
<tr>
<td><a href="#debugutilities">DebugUtilities</a></td>
<td><a href="#lookupparams">LookupParams</a></td>
</tr>
<tr>
<td><a href="#mark12">Mark12</a></td>
<td><a href="#report6">Report6</a></td>
</tr>
<tr>
<td><a href="#searchparams">SearchParams</a></td>
</tr>
</tbody>
</table>


## Arrays

A collection of purely functional utilities for working with arrays

### ArrayMerge(rightArray, prependage)

Prepends an object at the start of an array (without altering it) and returns the new array.

| Name | Description |
| ---- | ----------- |
| rightArray | *System.Object*<br>An array, at the start of which, `prependage` will be prepended. |
| prependage | *System.Object[]*<br>An object to prepend to the array `rightArray` |

#### Returns

An array resulting form appending `prependage` to `leftArry`.

### ArrayMerge(leftArray, appendage)

Appends an object onto an array (without altering it) and returns the new array.

| Name | Description |
| ---- | ----------- |
| leftArray | *System.Object[]*<br>An array, at the end of which, `appendage` will be appended. |
| appendage | *System.Object*<br>An object to append to the array `leftArray` |

#### Returns

An array resulting form appending `appendage` to `leftArry`.

### ArrayMerge(leftArray, rightArray)

Merges 2 arrays (without altering either) and returns the new array. Will attempt a narrowing conversion (e.g. `String` to `Integer`) if only one array is String(). If this converion fails for any item, the opposing, widening converion will be used. If the arrays are of differing, non-string types, both will be converted to `String` before merging.

| Name | Description |
| ---- | ----------- |
| leftArray | *System.Object[]*<br>The first array |
| rightArray | *System.Object[]*<br>The 2nd array |

#### Returns

An array resulting form appending `rightArray` to `leftArry`.

### RemoveDuplicates(items)

Create a version of an array without duplicate elements

| Name | Description |
| ---- | ----------- |
| items | *System.Object[]*<br>An array of any type and size |

#### Returns

An array of type `Object`, containing the non-duplicate elements from `items` in the same order, but without any elements that already appeared at lower indices.

#### Example

Removing duplicate 2s from an array of Integers 
```
 RemoveDuplicates({1, 2, 3, 2, 2}) => {1, 2, 3} 
```


### SumArray(nums)

Attempts to sum the items in `nums` by parsing them as integers.

| Name | Description |
| ---- | ----------- |
| nums | *System.Object[]*<br>An array of any type and size. Will attempt to parse Strings and Dates to Integers. Doubles will be treated as 0 unless they are integer. |

#### Returns

An integer sum of the elements in `nums`. If no parses were possible, 0 is returned.

#### Example

Summing an array of Integers 
```
 SumArray({1, 2}) => 3
```


#### Example

Summing an array of integers stored as doubles 
```
 SumArray({1.0, 2.0}) => 3
```


#### Example

Summing an array of Doubles counts non-integers as 0 
```
 SumArray({1.0, 2.5}) => 1
```


#### Example

Parsing an array of Strings containing integers 
```
 SumArray({"1", "2"}) => 3
```



## ColourScale

Create a colour scale - e.g. red-orange-green - in an SSRS report (one scale per report) and retrieve colours X% of the way along it.

#### Remarks

Usually it's unwise to expect an SSRS report to correctly maintain the state of custom code objects - they should be used as pure functions. In this case though, the global variable `header_colour_scale` is used to store state. This is safe for the reasons explained in the remarks for the function <a href="#colourfromscale-fraction-first-second-third-">#colourfromscale-fraction-first-second-third-</a>.

### ColourFromScale(fraction, first, second, third)

Retreives a colour `fraction` of the way along a colour scale. If the scale doesn't exist, it creates it using 2 or 3 hexadecimal colours specified by the `first`, `second` (and optionally `third`) arguments.

| Name | Description |
| ---- | ----------- |
| fraction | *System.Double*<br>A double, f where 0.0 <= f <= 1.0, representing the fraction along the scale of the desired colour. See examples. |
| first | *System.String*<br>The colour at 0% on the colour scale. A hexadecimal colour stored in a String. The hex value should have all 6 characters, not just 3. e.g. `"#00ff00"`, not `"#0f0"`, for the colour green. |
| second | *System.String*<br>A hexadecimal colour stored in a String. Will be the colour at 100% on the colour scale if the `third` parameter is omitted. Otherwise it will be at 50%. |
| third | *System.String*<br>Optional. A hexadecimal colour stored in a String. Will be the colour at 100% on the colour scale if supplied. |

#### Returns



#### Remarks

Checks whether the colour scale has been lost (or never existed) before it uses it, and recreates it if it necessary. This is why the data to recreate the scale must always be passed when the caller attempts to retrieve a colour.

#### Example

Using an red-orange-green colour scale 
```

         >>> ColourFromScale(1, "#ff0000", "#ffbf00", "#00ff00")
         "#00ff00"
         >>> ColourFromScale(0.5, "#ff0000", "#ffbf00", "#00ff00")
         "#ffbf00"
         >>> ColourFromScale(0.2, "#ff0000", "#ffbf00", "#00ff00")
         "#ff4d00"
     
```



## DebugUtilities

These ulitiles are useful in debugging an SSRS report, but should not be included in the shipped version of any report.


## LookupParams

A collection of pure functions that find and return items within SSRS parameters, using various matching strategies.

#### Remarks

Where a function accepts a 'match-strategy' as a parameter, it expects a character, which must be one of: 
- `"E"C` - 'Equals': A match is found when the `searchItem` equals an item in (the searched side of) the SSRS parameter.
- `"S"C` - 'Starts with': The `searchItem` parameter should be an object with a meaningful String representation\*. A match will be an object in (the searched side of) the SSRS parameter, with a meaningful String representation\*, that starts with** the `searchItem`.
- `"C"C` - 'Contains': The `searchItem` parameter should be an object with a meaningful String representation\*. A match will be an object in (the searched side of) the SSRS parameter, with a meaningful String representation\*, that contains** the `searchItem`.
- `"R"C` - 'Regular Expression': The `searchItem` parameter should be an object with a meaningful String representation\*, interpretable as a Regular Expression. A match will be an object in (the searched side of) the SSRS parameter, with a meaningful String representation\*, that the Regular Expression accepts. For guidance on Regular Expressions in VB, <a href="https://docs.microsoft.com/en-us/dotnet/standard/base-types/regular-expression-language-quick-reference">https://docs.microsoft.com/en-us/dotnet/standard/base-types/regular-expression-language-quick-reference</a>.

\*The 'String representation' is the result of calling its #ToString() method. This will not be meaningful if `searchItem` is an array. Obviously if the `searchItem` or the elements in (the searched side of) the SSRS parameter are Strings, they are their own String representations.

**Wildcards are not recognised by the 'starts-with' and 'contains' strategies; use the 'regex' match-strategy if you need wildcards.


### LookupAllMatchingParams(valueOrLabel, searchItem, param, matchStrategy)

Get the 'partners' of all items in either the Values or Labels of an SSRS parameter that equal the `searchItem` using the specified `matchStrategy`. Returns the results in an array.

| Name | Description |
| ---- | ----------- |
| valueOrLabel | *System.String*<br>Either the word `"value"` or `"label"` as a string (using any case). If `"value"` is passed, the `param`'s Values are searched for matches and the its Labels at the matching positions are returned. If `"label"` is passed, searches the Labels and returns the corresponding Values. |
| searchItem | *System.Object*<br>The thing being searched for in the param. This is usually the same type as the elements being searched in the `param`, but this isn't necessary, provided you heed the remarks here: <a href="#lookupparams">#lookupparams</a>. |
| param | *System.Object*<br>An SSRS parameter containing both Values and Labels. A single-value param is acceptable, and any type is fine, provided you heed the remarks here: <a href="#lookupparams">#lookupparams</a>. |
| matchStrategy | *System.Char*<br>A character denoting the match-strategy; one of: <br>- E - Equals<br>- S - Starts with<br>- C - Contains<br>- R - String interpretable as a Regular Expression<br>For more information on match-strategies, see the remarks here: <a href="#lookupparams">#lookupparams</a>. |

#### Returns

An array of the labels/values in the same positions in the param as the values/labels that matched. (If none matched, the array is empty.)

*System.ArgumentException:* Thrown if a 'contains' or 'starts-with' match-strategy is selected, but either the `searchItem` or the param's values/labels (whichever is being searched) is not meaningfully representable as a String.

#### Example

Find the IDs of all the students whose last name ends with "Bain" 
```

 >>> param = {
     Value: [0123,      3456,    6789,     8901],
     Label: ["MacBain", "Smith", "McBain", "Jones"]
 }
 >>> LookupAllMatchingParams("label", "Bain$", param, "R"C)
     {"MacBain", "McBain"}
 >>> LookupAllMatchingParams("label", {"not", "stringifiable"}, param, "S"C, False)
 ArgumentException
     
```
The param is defined in JavaScript object notation for illustrative purposes - this code isn't valid VB.

### LookupAllMatchingParams(valueOrLabel, searchItem, param)

Get the 'partners' of all items in either the Values or Labels of an SSRS parameter that equal the `searchItem`. For full parameter documentation, see the delegate function <a href="#lookupallmatchingparams-valueorlabel-searchitem-param-matchstrategy-">#lookupallmatchingparams-valueorlabel-searchitem-param-matchstrategy-</a>.

| Name | Description |
| ---- | ----------- |
| valueOrLabel | *System.String*<br> |
| searchItem | *System.Object*<br> |
| param | *System.Object*<br> |

### LookupNthParam(number, param)

Get the Nth item from an SSRS parameter's Values (as opposed to its Labels). For full parameter documentation, see the delegate function <a href="#lookupnthparam-valueorlabel-number-param-">#lookupnthparam-valueorlabel-number-param-</a>.

| Name | Description |
| ---- | ----------- |
| number | *System.Int32*<br> |
| param | *System.Object*<br> |

#### Example

Find the ID of the 2nd student in the parameter 
```

 >>> param = { Value: [0123, 3456, 6789] }
 >>> LookupNthParam(2, param)
 3456
     
```
The param is defined in JavaScript object notation for illustrative purposes - this code isn't valid VB.

### LookupNthParam(valueOrLabel, number, param)

Get the Nth Value or Label from an SSRS parameter

| Name | Description |
| ---- | ----------- |
| valueOrLabel | *System.String*<br>Either the word `"value"` or `"label"` as a string (using any case). If `"value"` is passed, the `param`'s `number` Value is returned. If `"label"` is passed, the `param`'s `number` Label is returned. |
| number | *System.Int32*<br>The position in the param from which the Value/Label will be returned |
| param | *System.Object*<br>An SSRS parameter. It may not be a single-value param, but it may have any type. It is acceptable for the `param` to not have Labels, but if so, the value of `valueOrLabel` must be `"value"`. |

#### Example

Find the learnerCode of the 2nd student in a parameter 
```

 >>> param = {
     Value: [0123, 3456, 6789],
     Label: ["a01", "b34", "c67"
 }
 >>> LookupNthParam("label", 2, param)
         3456
     
```
The param is defined in JavaScript object notation for illustrative purposes - this code isn't valid VB.

### LookupParam(valueOrLabel, searchItem, param, useBinarySearch)

Get the 'partner' of the 1st item that equals the `searchItem` using Binary Search. For full parameter documentation, see the delegate function <a href="#lookupparam-valueorlabel-searchitem-param-nthmatch-matchstrategy-usebinarysearch-">#lookupparam-valueorlabel-searchitem-param-nthmatch-matchstrategy-usebinarysearch-</a>

| Name | Description |
| ---- | ----------- |
| valueOrLabel | *System.String*<br> |
| searchItem | *System.Object*<br> |
| param | *System.Object*<br> |
| useBinarySearch | *System.Boolean*<br> |

#### Example

Find the ID of the student with a certain Learner Code 
```

 >>> param = {
     Value: [0123, 3456, 6789],
     Label: ["a01", "b34", "c67"]
 }
 >>> LookupParam("label", "b34", param, True)
 3456
     
```
The param is defined in JavaScript object notation for illustrative purposes - this code isn't valid VB.

### LookupParam(valueOrLabel, searchItem, param, matchStrategy, useBinarySearch)

Get the 'partner' of the 1st item that matches the `searchItem` using the specified match strategy and Binary Search. For full parameter documentation, see the delegate function <a href="#lookupparam-valueorlabel-searchitem-param-nthmatch-matchstrategy-usebinarysearch-">#lookupparam-valueorlabel-searchitem-param-nthmatch-matchstrategy-usebinarysearch-</a>

| Name | Description |
| ---- | ----------- |
| valueOrLabel | *System.String*<br> |
| searchItem | *System.Object*<br> |
| param | *System.Object*<br> |
| matchStrategy | *System.Char*<br> |
| useBinarySearch | *System.Boolean*<br> |

#### Remarks

It is not possible to pass `useBinarySearch:=True` with `matchStrategy:="C"C` or `matchStrategy:="R"C`, because there is no ordering of the parameter that would allow a binary search to run without skipping elements.

#### Example

Find the ID of the student with a certain Learner Code 
```

 >>> param = {
     Value: [0123, 3456, 6789],
     Label: ["a01", "a34", "c14"]
 }
 >>> LookupParam("label", "a34", param, "E"C, True)
 3456
 >>> LookupParam("label", "a", param, "S"C, True)
 0123
 >>> LookupParam("label", "1", param, "C"C, True)
 InvalidBinarySearchException
 >>> LookupParam("label", "...", param, "R"C, True)
 InvalidBinarySearchException
     
```
The param is defined in JavaScript object notation for illustrative purposes - this code isn't valid VB.

### LookupParam(valueOrLabel, searchItem, param, matchStrategy)

Get the 'partner' of the 1st item that matches the `searchItem` using the specified `matchStrategy`. For full parameter documentation, see the delegate function <a href="#lookupparam-valueorlabel-searchitem-param-nthmatch-matchstrategy-usebinarysearch-">#lookupparam-valueorlabel-searchitem-param-nthmatch-matchstrategy-usebinarysearch-</a>

| Name | Description |
| ---- | ----------- |
| valueOrLabel | *System.String*<br> |
| searchItem | *System.Object*<br> |
| param | *System.Object*<br> |
| matchStrategy | *System.Char*<br> |

#### Example

Find the ID of the student with a certain Learner Code 
```

 >>> param = {
     Value: [0123, 3456, 6789],
     Label: ["a01", "b34", "c67"]
 }
 >>> LookupParam("label", "c67", param, "E"C)
 6789
 >>> LookupParam("label", "b", param, "S"C)
 3456
 >>> LookupParam("label", "6", param, "C"C)
 6789
 >>> LookupParam("label", "1$", param, "R"C)
 01234
     
```
The param is defined in JavaScript object notation for illustrative purposes - this code isn't valid VB.

### LookupParam(valueOrLabel, searchItem, param, nthMatch, matchStrategy, useBinarySearch)

Search along one side (either the Values or Labels) of an SSRS parameter (`param`), finding the Nth item (`nthMatch`) that matches the `searchItem` using the specified `matchStrategy`. Then return the object in the array on the other side, but at the same position as the match.

| Name | Description |
| ---- | ----------- |
| valueOrLabel | *System.String*<br>Either the word `"value"` or `"label"` as a string (using any case). If `"value"` is passed, the `param`'s Values are searched for matches and the its Label at the last matching position is returned. If `"label"` is passed, searches the Labels and returns a Value. |
| searchItem | *System.Object*<br>The thing being searched for in the param. This is usually the same type as the elements being searched in the `param`, but this isn't necessary, provided you heed the remarks here: <a href="#lookupparams">#lookupparams</a>. |
| param | *System.Object*<br>An SSRS parameter containing both Values and Labels. A single-value param is acceptable, and any type is fine, provided you heed the remarks here: <a href="#lookupparams">#lookupparams</a>. |
| nthMatch | *System.Int32*<br>When `nthMatch` matches are found, the value/label (as appropriate) at the same position as the `nthMatch` is returned. If there are fewer than `nthMatch` matches, `Nothing` is returned. |
| matchStrategy | *System.Char*<br>A character denoting the match-strategy; one of: <br>- E - Equals<br>- S - Starts with<br>- C - Contains<br>- R - String interpretable as a Regular Expression<br>For more information on match-strategies, see the remarks here: <a href="#lookupparams">#lookupparams</a>. |
| useBinarySearch | *System.Boolean*<br>Pass `True` if the `param` is sorted by its `valueOrLabel`. If so, binary-search (O(log(n))) will be used. (Otherwise O(n).) Note that an SSRS query is gauranteed to be sorted by its first field iff it's in its own query group (typically this will mean the field name is repeated above the field). |

#### Returns


If a match is found: The Label/Value in the same position in the `param` as the Value/Label that matched.

If a match is not found: `Nothing`


*System.ArgumentException:* Thrown if a 'contains', 'regex' or 'starts-with' match-strategy is selected, but either the `searchItem` or the param's Values/Labels (whichever is being searched) is not meaningfully representable as a String.

*BinarySearchParams.InvalidBinarySearchException:* Thrown if `useBinarySearch:=True` is passed with `matchStrategy:="C"C` or `matchStrategy:="R"C`, because there is no ordering of the parameter that would allow a binary search to run without skipping elements.

#### Example

Find the ID of the student with a certain Learner Code 
```

 >>> param = {
     Value: [0123, 3456, 6789],
     Label: ["a01", "a34", "c14"]
 }
 >>> LookupParam("label", "a", param, 2, "S"C, True)
 3456
 >>> LookupParam("label", {"not", "stringifiable"}, param, 1, "S"C, False)
 ArgumentException
 >>> LookupParam("label", "1", param, 1, "C"C)
 InvalidBinarySearchException
     
```
The param is defined in JavaScript object notation for illustrative purposes - this code isn't valid VB.

### LookupParam(valueOrLabel, searchItem, param, nthMatch, matchStrategy)

Get the 'partner' of the nth item that matches the `searchItem` using the specified `matchStrategy`. For full parameter documentation, see the delegate function <a href="#lookupparam-valueorlabel-searchitem-param-nthmatch-matchstrategy-usebinarysearch-">#lookupparam-valueorlabel-searchitem-param-nthmatch-matchstrategy-usebinarysearch-</a>

| Name | Description |
| ---- | ----------- |
| valueOrLabel | *System.String*<br> |
| searchItem | *System.Object*<br> |
| param | *System.Object*<br> |
| nthMatch | *System.Int32*<br> |
| matchStrategy | *System.Char*<br> |

#### Example

Find the ID of the student with a certain Learner Code 
```

 >>> param = {
     Value: [0123, 3456, 6789],
     Label: ["a01", "a34", "c14"]
 }
 >>> LookupParam("label", "a", param, 2, "S"C)
 3456
 >>> LookupParam("label", "1", param, 1, "C"C)
 0123
 >>> LookupParam("label", "...", param, 3, "R"C)
 6789
     
```
The param is defined in JavaScript object notation for illustrative purposes - this code isn't valid VB.

### LookupParam(valueOrLabel, searchItem, param, nthMatch)

Get the 'partner' of the Nth item equalling the `searchItem`. For full parameter documentation, see the delegate function <a href="#lookupparam-valueorlabel-searchitem-param-nthmatch-matchstrategy-usebinarysearch-">#lookupparam-valueorlabel-searchitem-param-nthmatch-matchstrategy-usebinarysearch-</a>

| Name | Description |
| ---- | ----------- |
| valueOrLabel | *System.String*<br> |
| searchItem | *System.Object*<br> |
| param | *System.Object*<br> |
| nthMatch | *System.Int32*<br> |

#### Example

Find the ID of the student with a certain Learner Code 
```

 >>> param = {
     Value: [0123, 3456, 6789],
     Label: ["a01", "b34", "b34"]
 }
 >>> LookupParam("label", "b34", param, 2)
 6789
     
```
The param is defined in JavaScript object notation for illustrative purposes - this code isn't valid VB.

### LookupParam(valueOrLabel, searchItem, param)

Get the 'partner' of the 1st item equalling the `searchItem`. For full parameter documentation, see the delegate function <a href="#lookupparam-valueorlabel-searchitem-param-nthmatch-matchstrategy-usebinarysearch-">#lookupparam-valueorlabel-searchitem-param-nthmatch-matchstrategy-usebinarysearch-</a>

| Name | Description |
| ---- | ----------- |
| valueOrLabel | *System.String*<br> |
| searchItem | *System.Object*<br> |
| param | *System.Object*<br> |

#### Example

Find the ID of the student with a certain Learner Code 
```

 >>> param = {
     Value: [0123, 3456, 6789],
     Label: ["a01", "b34", "c67"]
 }
 >>> LookupParam("label", "b34", param)
 3456
     
```
The param is defined in JavaScript object notation for illustrative purposes - this code isn't valid VB.


## Mark12

This module contains functions that are only expected to be useful in SSRS reports related to the yearly Mark-12 reporting cycle.

### LookupGroupScientifically(learnerID, param, matchStrategy)

If the subject is science or double science, the relevant group is found carefully by ensuring that it is the same discipline (e.g. discipline `Ph` matches between `11Ph/Gauss` and `10Ph/Euler`). If the subject is not a generic science, a normal lookup will be used.

| Name | Description |
| ---- | ----------- |
| learnerID | *System.String*<br>A learner ID, with a delimeter appended, if there one is used in the parameter |
| param | *System.String*<br>An SSRS parameter in this form: Value: [learnerID][delimeter]?[subjectCode] Label: [groupCode] The parameter MUST be ordered by its values. |
| matchStrategy | *System.String*<br>A character denoting the match-strategy; one of: <br>- E - Equals<br>- S - Starts with<br>- C - Contains<br> |

#### Returns

The group code that a learner is currently in for a subject


## Report6

This module contains functions that are only expected to be useful in the bi-termly cycle of reports for parents.

### CleanValue(mark, points, templateColName)

Sanatises a mark. Trims unnecessary decimal points and zeros from floats in Strings, or else, if the columns contains predicted grades, the points are appended to the mark, with a `#` seperator

| Name | Description |
| ---- | ----------- |
| mark | *System.String*<br>A mark, stored as a String |
| points | *System.String*<br>Points corresponding to a mark's position on a gradescale. If there is no relevant gradescale, `points` will be blank |
| templateColName | *System.String*<br>The name of the column in the template. Assumes that predicted grade columns contain "_PredGrade" |

#### Returns

If the mark is a float, e.g. "12.00000" => "12" Else if column name containes "_PredGrade", e.g. "A*", "20" => "A*#20" Else just the mark, unchanged

### EffectiveMark(vals, valIfBlank)

Calculate the average value of a series of 0 or more values in a string

| Name | Description |
| ---- | ----------- |
| vals | *System.String*<br>A string containing 0 or more numeric values delimited by `, ` |
| valIfBlank | *System.Double*<br>The value to return if `vals` is empty. Optional; the default is 40. |

#### Returns

The average of `vals` as a double, or 40.0 if `vals` is empty

### LookupParamIfPresent(valueOrLabel, groupLearner, column, param, matchStrategy)

Exits early if `column` is empty, but otherwise delegates to <a href="#lookupparam-valueorlabel-searchitem-param-matchstrategy-">#lookupparam-valueorlabel-searchitem-param-matchstrategy-</a>, passing `grouplearner & param`. This function exists to prevent logical errors in cases where either the 'starts-with' or 'contains' match-strategy is used, or `column` is empty. (If not for the early return, false positive matches would be found from any column.)

| Name | Description |
| ---- | ----------- |
| valueOrLabel | *System.String*<br> |
| groupLearner | *System.String*<br>The concatenation of a group code and a learner code. |
| column | *System.String*<br>The name of the Screen Column. If empty, `Nothing` is returned |
| param | *System.Object*<br> |
| matchStrategy | *System.Char*<br> |


## SearchParams

A collection of pure functions that test whether SSRS parameters have elements that match supplied criteria, often using various matching strategies.

#### Remarks


Some functions accepts a 'match-strategy' as a parameter. In these cases, read the remarks provided here: <a href="#lookupparams">#lookupparams</a>.

These functions are grouped (and distinguished from those in the <a href="#lookupparams">#lookupparams</a> module) they do not retrieve items from parameters, they just test for matches, returning either a boolean, or an Integer count of the matches.


### CountInArray(searchItem, arry, matchStrategy)

Counts all items in an array that match the `searchItem` (using the specified `searchItem`).

| Name | Description |
| ---- | ----------- |
| searchItem | *System.Object*<br>The thing being searched for in the param. This is usually the same type as the elements being searched in the `param`, but this isn't necessary, provided you heed the remarks here: <a href="#lookupparams">#lookupparams</a>. |
| arry | *System.Char*<br>The array being searched in. Typically either the Values or Labels of a param, but if so, note that the param must be multivalue. Any type is fine, provided you heed the remarks here: <a href="#lookupparams">#lookupparams</a>. |
| matchStrategy | *System.Object[]*<br>A character denoting the match-strategy; one of: <br>- E - Equals<br>- S - Starts with<br>- C - Contains<br>- R - String interpretable as a Regular Expression<br>For more information on match-strategies, see the remarks here: <a href="#lookupparams">#lookupparams</a>. |

#### Returns

The number of matches

*System.ArgumentException:* Thrown if a 'contains', 'regex' or 'starts-with' match-strategy is selected, but either the `searchItem` or the param's values/labels (whichever is being searched) is not meaningfully representable as a String.

#### Remarks

Beware that if the `searchItem` is an Integer from a query, it will be of type Long (int64), meaning that params of type Integer (Int32) will not match them unless they are cast to Integer.

#### Example

Check whether how many of certain subjects a param contains: 
```

 >>> param = {
     Value: ["Sc",      "Ar",  "Ar3D"],
     Label: ["Science", "Art", "Art 3D"]
 }
 >>> CountInArray("English", param.Label, "E"C)
 0
 >>> CountInArray("Ar", param.Label, "S"C)
 2
 >>> CountInArray("3", param.Value, "C"C)
 1
 >>> CountInArray(".{3,}", param.Label, "R"C)
 3
 >>> CountInArray({"not", "stringifiable"}, param.Value, "C"C)
 ArgumentException
     
```
The param is defined in JavaScript object notation for illustrative purposes - this code isn't valid VB.

### CountInArray(searchItem, arry)

Delegates to <a href="#countinarray-searchitem-matchstrategy-arry-">#countinarray-searchitem-matchstrategy-arry-</a>, using `equals` as a match strategy.

| Name | Description |
| ---- | ----------- |
| searchItem | *System.Object*<br> |
| arry | *System.Object[]*<br> |

### IsInArray(searchItem, arry, matchStrategy)

Tests whether an `searchItem` is in an array, using the specified `matchStrategy`.

| Name | Description |
| ---- | ----------- |
| searchItem | *System.Object*<br>The thing being searched for in the param. This is usually the same type as the elements being searched in the `param`, but this isn't necessary, provided you heed the remarks here: <a href="#lookupparams">#lookupparams</a>. |
| arry | *System.Object[]*<br>The array being searched in. Any type is fine, provided you heed the remarks here: <a href="#lookupparams">#lookupparams</a>. |
| matchStrategy | *System.Char*<br>A character denoting the match-strategy; one of: <br>- E - Equals (the default)<br>- S - Starts with<br>- C - Contains<br>- R - String interpretable as a Regular Expression<br>For more information on match-strategies, see the remarks here: <a href="#lookupparams">#lookupparams</a>. |

#### Returns

`True`, if the item is found in the array; `False` otherwise

*System.ArgumentException:* Thrown if a 'contains' or 'starts-with' match-strategy is selected, but either the `searchItem` or the param's values/labels (whichever is being searched) is not meaningfully representable as a String.

#### Example

Check whether a param contains certain subjects: 
```

 >>> param = {
     Value: ["Sc",      "Ar",  "Ar3D"],
     Label: ["Science", "Art", "Art 3D"]
 }
 >>> IsInArray("Sience", param.Label)
 True
 >>> IsInArray("English", param.Label, "E"C)
 False
 >>> IsInArray("Ar", param.Label, "S"C)
 True
 >>> IsInArray("3", param.Value, "C"C)
 True
 >>> IsInArray(".{3,}", param.Value, "R"C)
 True
     
```
The param is defined in JavaScript object notation for illustrative purposes - this code isn't valid VB.

### VLPairIsInParam(value, label, param)

Tests whether the parameter has a position where its value and label respectively match the `value` and `label` supplied.

| Name | Description |
| ---- | ----------- |
| value | *System.Object*<br>The object being searched for in the `param`'s Values |
| label | *System.Object*<br>The object being searched for in the `param`'s Labels. Although this can be any object, SSRS parameter Labels are always stored as Strings, so #ToString() will be called on this value, and the result tested for equality. |
| param | *System.Object*<br>An SSRS parameter containing both Values and Labels. A single-value param is acceptable, and any type is fine. |

#### Returns

True if matching value/label pair is found; false otherwise

#### Example

Testing whether a learner/group are in a param: 
```

 >>> param = {
     Value: ["12Sc/A", "12Sc/B", "12Sc/A"],
     Label: ["Jones",  "Smith",  "Smith"]
 }
 >>> VLPairIsInParam("12Sc/A", "Smith", param)
 True
 >>> VLPairIsInParam("12Sc/B", "Jones", param)
 False
     
```
The param is defined in JavaScript object notation for illustrative purposes - this code isn't valid VB.
