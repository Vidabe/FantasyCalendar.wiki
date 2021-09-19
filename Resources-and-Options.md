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

## Text alignment
The text inside each box can be aligned vertical and ragged. This is controlled *via*
```
tikz/box vertical = <top or t/center or c/bottom or b>
tikz/box ragged = <left/center/right>
```

E.g. you want the text to be aligned on the bottom on the box and flushed left:
`\tikz\PrintFantasycalendarBase[month=2001-1, week list, box size=fit-square, box draw = black, box vertical=bottom, box ragged=left];`


## Adding month and weekday labels

```
tikz/weekday label above
```
This option is only tested for `week list`. Prints the name of the respective weekday above each column.


```
/tikz/month label left
/tikz/month label left vertical
/tikz/month label right
/tikz/month label right vertical
/tikz/month label above centered
/tikz/month label above left
/tikz/month label above right
```

Adds a month label to the current calendar to the respective position.



## Scopes
The scope is pretty much equal to the one in tikz's calendar code (got figure) with one or two addons. The structure is the following:
 1. execute before day scope
 1. begin scope
    1. execute at begin day scope
    1. execute if-conditions
    1. draw box
    1. execute after box scope
    1. draw day (note, the box is drawn before the day!)
    1. execute at end day scope
 1. end scope
 1. execute after day scope

Like in the `calendar` library, code in `execute before day scope` and `execute after day scope` is executed outside a
scope, thus carrying over to the next days. Everything inside the scope only has effects until the end of the scope.
The respective tikz options are (in order of appearance and execution):
```
tikz/execute before day scope   = {<code>}
tikz/execute at begin day scope = {<code>}
tikz/execute after box scope    = {<code>}
tikz/execute at end day scope   = {<code>}
tikz/execute after box scope    = {<code>}
```


## Controlling the calendar
### Changing the spacing

Spacing between days (and also boxes) is controlled *via* `day xshift` and `day yshift`.
Spacing between months is controlled by `month xshift` and `month yshift`. 
```
tikz/day xshift   = <dimension>
tikz/day yshift   = <dimension>
tikz/month xshift = <dimension>
tikz/month yshift = <dimension>
```
Note that
setting `box size` (and `box width/height`) changes `day xshift` and `day yshift`.

### Adding moons
If moons are defined (see [Tutorial: Moons](https://github.com/Vidabe/FantasyCalendar/wiki/Moons)) you need to tell the calendar that you want to print them. This is
done by
```
tikz/add moons = <true/false>
```

### Changing the appearance of each day

```
/tikz/day code = <code>
```
This option essentially prints the day. You may change it, but it is probably better if you do not
(unless you now the code behind it) as I use a more modified version of the tikz' one.

```
/tikz/day font = <code>
```
`code` is executed before the text of each day is printed. Example, if you want to 
have a sans-serif font for your day use can use `day font=\sffamily`.

```
/tikz/day text = <code>       (initialliy: \%d-)
```
Defines the text to be printed for each day. (Note that changing this does *not*
override moons and notes.) 

Example: Add an "x-" before each day number:
`\tikz\PrintFantasycalendarBase[month=2001-1, week list, box size=fit-square, box draw = black, day text={x-\%d-}, ];`.

### Weekday texts and fonts
```
/tikz/weekday text = <code>        (initially: \%wt)
/tikz/weekday font = <code>
/tikz/weekday code = <code>
```
Sets the text or font or code (which prints text and font) of weekdays to `<code>`.

### Month texts and fonts

```
/tikz/month code = <code>  
/tikz/month text = <code>                 (initially: <add year to month-hook> \%mt <## month add number-hook> <add year to month-hook>
/tikz/month font = <code>                 (initially: \Large\bfseries)
/tikz/month add number = <code>
/tikz/add year to month = <left/right>    (default: left)
```
`month code/text/font` behave the same as `day code/text/font`. `month code` is by default `\%mt` plus some hooks,
but using this option is no problem, it will just overwrite the hooks for `month add number` and `add year to month`
which you can add by hand.

`month add number` adds `<code>` after `\%mt`. In `\PrintFantasyCalendarYear` this option is set to
`month add number={\space[\%m0]}` in order to add the month-number is brackets to the name of the month.

`add year to month` adds `\%y0` to either the left or right side of `\%mt`.


## Shorthands

**Print days**
* `d-` prints the current day in the shortest possible form.
* `d=` prints the current day in the shortest possible form, but adds an invisible space for alignment.
* `d0` print the current day in a n-digit presentation with n being the maximum number of digits days can have.

**Print months**
* `m-` print the current month in the shortest possible form.
* `m=` see `d=`.
* `m0` see `d0`.
* `mt` prints the name of the current month.

**Print years**
* `y-` print the current year in the shortest possible form.
* `y=` same as `y-`.
* `y0` same as `y-`.

**Print weekday**
* `w-` prints the current weekday (warning: the last day of the week is numbered as `0`. The first day of the week is at `1`).
* `wt` print the name of the current weekday.

**Print current ordinal day**
* `o-` prints the current ordinal day number (note: this is the number from the first day of year 0 to now)
* `o=` same as `o-`
* `o0` same as `o0`

**Print the ordinal day from the start of the year**
* `s-` prints the running day from the start of the year
* `s=` same as `s-`
* `s0` same as `s-`

**Print  weeknumber**
* `k-` prints the current weeknumber in the shortest possible form.
* `k=` see `d=`
* `k0` see `d0`

## Public functions and variables

Here some public variables:
* `\fantasybaseordinalint` stores the current ordinal.
* `\fantasybaseyear` stores the current year
* `\fantasybasemonth` stores the current month
* `\fantasybaseday` stores the current day
* `\fantasybaseweekday` stores the current weekday
* `\fantasybaseweeknumber` stores the current weeknumber
* `\fantasybaseleapyear` is 1 if the current year is a leap year; 0 else.

And here some functions:
* `\bfcalisotoordinal{<iso-date>}{<integer variable>}` Converts an iso-date to an ordinal number and stores it in `<integer variable>` (note: `<integer variable>` is defined by e.g. `\int_new:N` or `\newcount`).
* `\bfcalordinaltodate{<ordinal-number>}{<year token variable>}{<month token variable >}{<day token variable>}`. Converts the `<ordinal number>` into the year, month and day and stores them into their respective variable (def'ed by e.g. `\tl_new:N` or technically also a `\newcommand`).
* `\bfcalprintdaystilstartofyear{<year>}` prints the number of days till the start of `<year>`.
* `\bfcalordinaltoweekday{<ordinal-number>} Converts the `<ordinal-number>` into the weekday. `1` is the first day of the week, `2` the second, etc. Attention: The last day of the week is denoted by `0`.
* `\bfcalnumbertominimumdigits{<number>}{<digits>}. `<digits>` is an integer. `<number>` is printed to have at least `<digits>` digits.
* `\bfcalnumbertominimumdigitsspace{<number>}{<digits>}` same as before, but adds invisible space instead of `0`.
* `\bfcalnumbertominimumdigitsbase{<number>}{<digits>}{<text>}`. Same as before, but fills the space with `<text>`.