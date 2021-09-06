Like mentioned many times, this code is a more extended copy of tikz's calendar library 
(whose documentation you can find [here on CTAN](https://mirror.easyname.at/ctan/graphics/pgf/base/doc/pgfmanual.pdf). Nonetheless, some changes were made or some stuff was added and I think its best to document some stuff.

# Calendar Commands
### Printing the whole year
I think the most useful calendar command is `\PrintFantasyCalendarYear` which was already introduced in 
the [Tutorial](https://github.com/Vidabe/FantasyCalendar/wiki/Home/_edit). Here is its syntax:

```
\PrintFantasyCalendarYear[<options>]{<year-range>}{<if-conditions>}
```

* `<options>` are all available tikz options. The options defined by this package are documented as `/tikz/<option>`.
* `<year-range>` is either a single integer (e.g. "2001") or a range of years seperated by `to` ("2001 to 2005").
* `<if-conditions>` are explained in the [Tutorial: If Conditions](https://github.com/Vidabe/FantasyCalendar/wiki/If-Conditions). They are of the syntax `if (<date condition>) <options or commands>` with an optional `else <else options or commands>` afterwards.

### The core command
While I think that `\PrintFantasyCalendarYear`  is the easier to use, it is in the end nothing more than a wrapper for
the core command that is `\PrintFantasycalendarBase` which has an equal syntax to tikz's `\calendar` command
and needs to be put into a `tikzpicture` environment:
```
\PrintFantasycalendarBase <speciification> ;
```
<speciification> is one or more of the following elements: 
* `[<options>]` Similar to above, here options are given in square brackets.
* `(<name>)` see the tikz documentation.
* `at (<coordinate>)` see also the tikz documentation.
* `if (<date condition>) <options or commands>` optionally followed by `else <else option or command>`.



### Specifying the date
Specifying the date to be printed is available via the following options:

```
  /tikz/dates  = <start date> to <end date>
  /tikz/months = <year-month start> to <year-month end>
  /tikz/months = <year-month start> to <year-month end>
  /tikz/month  = <year-month>
  /tikz/year   = <year>
```

*  `/tikz/dates = <start date> to <end date>` Here `<start date>` and `<end date>` need to be of the iso format "year-month-day", e.g. ("2006-01-01 to 2006-05-01"), but you can replace the month or day by `last`. E.g. "2006-last-1" specifies the the first day of the last month in 2006. "2006-last-last" specifies the last day of the last month in 2006.
*  `/tikz/months = <year-month start> to <year-month end>`. Similar to `<start date>` and `<end date>`, except that the day is not given. So, "months=2006-01 to 2006-05" is a shortcut for `dates=2006-01-1 to 2006-05-last`.
*  `/tikz/month = <year-month>`. Example,`month=2006-9` is a shortcut for `dates=2006-9-1 to 2006-9-last`.
*  `/tikz/year = <year>`. Says that a whole year is to be printed. A shortcut for `dates=<year>-1-1 to <year>-last-last`.

### Calendar types
There are two predefined types of calendars: `week list` and `month list`. For `\PrintFantasyCalendarYear` `week list` is 
used.

Example: `\tikz\PrintFantasycalendarBase[months=2001-1to2001-2, week list];`

## Box size, draw, fill and sep
Setting the size of the box can be done with these options. The first set the width, the second the height and the last both box dimension at once. `<dimension>` is any valid TeX-dimension (e.g. `2cm`, `1in`, etc.). Instead one can also use `fit` which tries to fit the box the box width or height respective (note: 
`fit` pretty mich only works with `week list`). For `box size` one can also use `fit-square` which is similar to `fit`,
but creates squared boxes.
```
  tikz/box width  = <dimension/fit>
  tikz/box height = <dimension/fit>
  tikz/box size   = <dimension/fit/fit-square>
```
Setting the size is not enough, one also needs to specify that a box is to be drawn at all! Drawing or filling the box
can be done with the following commands:
```
  tikz/box draw = <colour/tikz option>
  tikz/box fill = <colour/tikz option>
```

E.g. setting the box size (height and width) to 3cm, drawing a black border and filling box itself red can be done via
`\tikz\PrintFantasycalendarBase[month=2001-1, week list, box size=3cm, box draw = black, box fill = red];`

Inner and outer sep of the boxes can be controlled by the following options (`<dimension>` is again a valid TeX-dimension). The `inner` seperation is the distance between box and Text inside; `outer` denotes the distance between boxes. 
```
  tikz/box inner xsep = <dimension>        (initially set to 2pt)
  tikz/box inner ysep = <dimension>        (initially set to 2pt)
  tikz/box inner sep  = <dimension>
  tikz/box outer xsep = <dimension>        (initially set to 0pt)
  tikz/box outer ysep = <dimension>        (initially set to 0pt)
  tikz/box outer sep  = <dimension>
```

Example: Make it so that there is a small distance between each box: 
`\tikz\PrintFantasycalendarBase[month=2001-1, week list, box size=fit-square, box draw = black, box outer sep=5pt];`

