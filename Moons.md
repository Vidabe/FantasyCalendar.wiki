Adding moon to your calendar is quite easy with

```
\NewFantasyMoon \MoonName {<lunar-cycle>} {<initial-offset>}
```

`<lunar-cycle>` is the number (integer) of days it takes the moon to go from full-moon to next full-moon. 
`<initial-offset>` is a number (also integer) that shift the whole moon-phase by said number.
`\MoonName` is a command and the name of the moon going to be used. So,

```
\NewFantasyMoon \MoonA {38} {0}
\NewFantasyMoon \MoonB {17} {5}
```
creates two moons, `\MoonA` and `\MoonB` with a lunar cycle of 38 and 17 days respectively. `\MoonA` has an initial shift
of 0 days (so no shift at all), `\MoonB` of 5 days.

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


\NewFantasyMoon \MoonA {38} {0}
\NewFantasyMoon \MoonB {17} {5}

\begin{document}

%% Moons are automatically added to \PrintFantasyCalendarYear in order of definition.
\PrintFantasyCalendarYear{417}
  {
    %%
  }

\end{document}
```

After compiling this example, you may notice that new-moons have the letter "N" inside, while full-moons 
have a "V" inside them. This is by design to make it easier (or able at all) for the user to see when a full/new
moon is reached. "N" is for "New-moon", "V" for ... well, "Vollmond" ("Full moon" in german).

It also takes a bit more time to compile the calendar.


# Additional If conditions
[If conditions](https://github.com/Vidabe/FantasyCalendar/wiki/If-Conditions) for moons are also available.
