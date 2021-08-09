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

The easiest way to print a whole year is to use `\PrintFantasyCalendarYear{year}{optional-if-statements}`. 
To print the whole year 417 just write

```
   \PrintFantasyCalendarYear{417}{} %% Print year 417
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

![The result can be seen here.](https://github.com/Vidabe/FantasyCalendar/blob/main/example-calendar-1.pdf)
