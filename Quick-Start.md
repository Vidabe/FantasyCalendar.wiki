# Calendar Setup

Before anything, the code is loaded using
```
\input{fantasycalender.code}
```
in your preamble. (Note that your TeX Distribution needs to be up-to-date.)

First, one needs to setup the calendar itself by defining the number of months, days per month,
the offset the year 0 starts and days per week. Those things can be given *via* `\FantasyCalendarAddMonths`
and `\FantasyCalendarAddDays`.

The syntax is `\FantasyCalendarAddMonths{offset}{month=days-list}` and `\FantasyCalendarAddDays{weekdays-list}`,
here is an example:

```
\FantasyCalendarAddMonths{3} %% first day of year 0 starts on day 4 (3+1)
  {
    Month-A = 30 , %% First month is 'Month-A' and it has 30 days
    Month-B = 13 , %% Second month is 'Month-B' and it has 13 days
    Month-C = 40 , %% etc.
    ...
    Month-X = 38 ,
  }

\FantasyCalendarAddDays{Day-A, Day-B, ..., Day-N} %% First weekday is called 'Day-A', second is 'Day-B', etc.
```

The easiest way to print a whole year is to use 
```
\PrintFantasyCalendarYear[optional arguments]{<year>}{optional-if-statements}
```
where `<year>` can either be a number ("417", "3", etc.) or two numbers separated by `to` (`417 to 418`)
To print the whole year 417 just write

```
   \PrintFantasyCalendarYear{417}{} %% Print year 417
```
To print a range of years do 
```
   \PrintFantasyCalendarYear{417 to 419}{} %% Print year 417 to 419
```

Here is a full example

```
% !TEX encoding = UTF-8 Unicode
\documentclass[paper=landscape]{scrartcl}

\usepackage[margin=1cm]{geometry}

\input{fantasycalender.code}

\FantasyCalendarAddMonths{3} %% first day of year 0 starts on day 4 (3+1)
  {
    Month-A = 30 , %% First month is 'Month-A' and it has 30 days
    Month-B = 35 , %% Second month is 'Month-B' and it has 35 days
    Month-C = 31 , 
    Month-D = 32,
    Month-E = 37 ,
    Month-X = 34 ,
  } 
%% There are a total of 6 months per year

%% Each week has 5 days
\FantasyCalendarAddDays{Day-A, Day-B, Day-C, Day-D, Day-N}
\begin{document}

\PrintFantasyCalendarYear{417}{} %% Print year 417

\end{document}
```



[The result can be seen here](https://github.com/Vidabe/FantasyCalendar/blob/main/example-calendar-1.pdf). 


## Examples

The code region contains a lot of examples for e.g. [DnD5e](https://github.com/Vidabe/FantasyCalendar/blob/main/DnD5e.tex), [a fantasy calendar](https://github.com/Vidabe/FantasyCalendar/blob/main/Fantasy1.tex), [a warhammer 40k one](https://github.com/Vidabe/FantasyCalendar/blob/main/40k.tex), a [Klingon](https://github.com/Vidabe/FantasyCalendar/blob/main/Klingon.tex) and even [our own calendar](https://github.com/Vidabe/FantasyCalendar/blob/main/Greorgian.tex).


## Box customization
The boxes try to use the whole space available in textwidth and textheight. The box width can be changed by the
option `box width=dimension` (e.g. `box width=3cm`), the height by `box height=dimension` (e.g. `box height=2.5cm`). 
To set both at once use `box size=dimension`. `dimension` can also be replaced by the key-word `fit`; using
`box width=fit` tells the boxes to make use of the available textwidth; same goes for `box height=fit` (using available textheight); `box size=fit` is the same as `box height=fit, box width=fit` and is the default for `\PrintFantasyCalendarYear`. The option `box size` also allows the value `fit-square`; which tries to fit at least
one of the dimensions to the available space and shrinks the other down in order to make square boxes. Example:

```
\PrintFantasyCalendarYear[box size=fit-square]{417}{} %% Print year 417
```

This can look a bit awkward so it isn't the default.