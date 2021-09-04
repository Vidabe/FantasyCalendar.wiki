Like mentioned many times, this code is a more extended copy of tikz's calendar library 
(whose documentation you can find [here on CTAN](https://mirror.easyname.at/ctan/graphics/pgf/base/doc/pgfmanual.pdf). Nonetheless, some changes were made or some stuff was added and I think its best to document some stuff.

# Calendar Commands
I think the most useful calendar command is `\PrintFantasyCalendarYear` which was already introduced in 
the [Tutorial](https://github.com/Vidabe/FantasyCalendar/wiki/Home/_edit). Here is its syntax:

```
\PrintFantasyCalendarYear[<options>]{<year-range>}{<if-conditions>}
```

* `<options>` are all available tikz options. The options defined by this package are documented as `/tikz/<option>`.
* `<year-range>` is either a single integer (e.g. "2001") or a range of years seperated by `to` ("2001 to 2005").
* `<if-conditions>` are explained in the [Tutorial: If Conditions](https://github.com/Vidabe/FantasyCalendar/wiki/If-Conditions). They are of the syntax `if (<date condition>) <options or commands>` with an optional `else <else options or commands>` afterwards.

