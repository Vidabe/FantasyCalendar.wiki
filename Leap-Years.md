Yup, you can also create leap years which may add or subtract some days from a given month in a specific year.
The syntax is the following:
```
\DefineLeapYear
  {
    year divisible by X;
    but (not) divisible by Y;
    but (not) divisible by Z;
    ...;
  }
  { month=+days-list }
```

The first line of the first argument is always the same and is the base for the leap year calculation:
`year divisible by X`. In those years `month=+days-list` is applied, which is a list of the month-names
and the number of days added/subtracted to them.

Example: In our standard calendar we have a leap year each 4th year (more or less). We also want this in
our example calendar, but we want to add 2 days to `Month-B` and -1 day to `Month-E`:

```
\DefineLeapYear
  {
    year divisible by 4;
  }
  { Month-B=2, Month-E=-1 }
```

But ... in our calendar we have a few exceptions: There is no leap year every 100 years, but there is 
still one every 400 years. We can also implement that:

```
\DefineLeapYear
  {
    year divisible by 4;
    but not divisible by 100;
    but divisible by 400;
  }
  { Month-B=2, Month-E=-1 }
```

Now we have a leap year every 4 years, but not every 100 years, but still every 400 years. Each leap year
adds +2 days to `Month-B` and -1 day to `Month-E`.


Full example:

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
