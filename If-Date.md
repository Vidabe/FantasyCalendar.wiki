Continuing with the last example:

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

\DefineLeapYear
  {
    year divisible by 4;
    but not divisible by 100;
    but divisible by 400;
  }
  { Month-B=2, Month-E=-1 }


\begin{document}

\PrintFantasyCalendarYear{417}{} %% Print year 417

\end{document}

```

one may note the empty mandatory argument after the year. This arguments allows if conditions, if a certain weekday is
reached, if we are beyond a certain date, etc. A better explanation can be found in the "pgfmanual" of the section "Calendar Library". The general syntax of the conditions is

```
if=(conditions)⟨code or options⟩ else ⟨else code or options⟩
```
(the else part is optional). A short example, if we want the end of the week to be colored red, one may write

```
\PrintFantasyCalendarYear{417}
  {
    if(end of week) [red]
  }
```
which colors the text of each `end of week` to "red". Specific dates can also be checked:
```
\PrintFantasyCalendarYear{417}
  {
    if(end of week) [red]
    if(Day-B) [blue]
  }
```
Note that for *this* example, `end of week` and `Day-N` would be an equal condition. *But* if you were to add another
day after "Day-N", said new day would be defined as the end of the week. 

Some quick examples, first using the "else" branch:
```
\PrintFantasyCalendarYear{417}
  {
    if(end of week) [red] else [blue]
  }
```
second coloring the box:
```
\PrintFantasyCalendarYear{417}
  {
    if(end of week) [red, box draw=red]
  }
```

The following if-conditions are defined:
* **`all`**  All tests are passed.
* **`<Weekday name>`** Each weekday given `\FantasyCalendarAddDays` is a valid option.
* **`equals`**`=<iso-date>` Check if the current date is equal to <iso-date> (year-month-day).
* **`at least`**`=<iso-date>` Check if the current date is equal or later to <iso-date>
