# Intro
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
(the else part is optional). `⟨code or options⟩` is best read in the "tikz" documentation. There is a lot of stuff
you can do.
A short example, if we want the end of the week to be colored red, one may write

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

# Available if-conditions

The following if conditions are predefined. `<reference-date>` can be either a date in ISO-Format (year-month-date)
or in the "month-date" format. E.g. "2004-06-23" is the date in year 2004, month 6 ("06" and "6" are treated the same)
on day 23. If only "06-23" is given, it is the 6th month on day 23 of any year. 
* **`all`**  All tests are passed.
* **`<Weekday name>`** Each weekday given `\FantasyCalendarAddDays` is a valid option.
* **`begin of week`** Is true if the current day is the first day of the week.
* **`end of week`** Is true if the current day is the last day of the week.
* **`equals`**`=<reference-date>` Check if the current date is equal to `<reference-date>` ("2004-06-23" checks specifiacilly if it is the 23rd of the 6th month in the year 2004. "06-23" or "6-23" checks if it is the 23rd day of the 6th month in any year).
* **`at least`**`=<reference-date>` Check if the current date is equal or later to `<reference-date>`.
* **`at most`**`=<reference-date>` Check if the the date is equal or before to `<reference-date>`.
* **`between`**`=<start reference>` **`and`** `<end reference>`. 
     Checks if the date is equal to `<start reference>`/`<end reference>` or between those two.
* **`day of month`**`=<number>` Checks if the day of month is equal to `<number>`. By default `<number>` is `1`.
* **`start of month`** is the same as `day of month=1`
* **`end of month`**`=<number>` Checks if the day of month is `<number>` starting from the end of month. 
     `end of month = 1` tests if it is the last day of the month; `end of month=2` is true if it is the second to last day.
* **`leap year`** is true if the current year is a leap year (is always false if no leap years are defined).
* **`leap year day`** is true if the current day only exists in a leap year (does only work for added days, not
     subtracted days; is also always false if no leap years are defined).


