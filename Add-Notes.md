There are two ways to add notes to days: `\FantasyCalendarDateEntry` and  `\FantasyCalendarOneTimeEntry`. 
The first is for events that happen every year (like birthdays), the second for one time events.
The syntax is as follows:

```
\FantasyCalendarDateEntry{<month>-<day>}[<if condition name>]{Note text}
\FantasyCalendarOneTimeEntry{<iso-date>}{Note text}
```

`<iso-date>` equals `<year>-<month>-<day>` (e.g. 2004-7-23), `<month>-<day>` (6-23) 
is like iso-date, just without year. `<if condition name>` is optional and defines a name used in
if conditions.

```
\FantasyCalendarDateEntry{2-18}[Birthday]{As Birthday}
\FantasyCalendarDateEntry{6-23}[Birthday]{Bs Birthday}
\FantasyCalendarDateEntry{6-25}[Birthday]{Cs Birthday}
\FantasyCalendarDateEntry{6-34}{Silvester}
\FantasyCalendarDateEntry{1-1}{New Year}
\FantasyCalendarDateEntry{3-3}{Harvestfestival}
\FantasyCalendarOneTimeEntry{418-4-2}{Meteorite Impact}
\FantasyCalendarOneTimeEntry{418-4-10}{Party died}
```

Those are automatically added to `\PrintFantasyCalendarYear`:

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


\FantasyCalendarDateEntry{2-18}[Birthday]{As Birthday} %% yearly event in month 2, day 18
\FantasyCalendarDateEntry{6-23}[Birthday]{Bs Birthday} %% yearly event in month 6, day 23
\FantasyCalendarDateEntry{6-25}[Birthday]{Cs Birthday}
\FantasyCalendarDateEntry{6-34}{Silvester}
\FantasyCalendarDateEntry{1-1}{New Year}
\FantasyCalendarDateEntry{3-3}{Harvestfestival}
\FantasyCalendarOneTimeEntry{417-4-2}{Meteorite Impact} %% only added in year 417, month 4, day 2
\FantasyCalendarOneTimeEntry{417-3-3}{Party died.}
\FantasyCalendarOneTimeEntry{417-4-10}{Party died again}


\begin{document}

\PrintFantasyCalendarYear{417}
  {
    if (Birthday) [red]
  }

\end{document}
```
# Customization

Changing the font of the notes is possible with the following tikz-keys (for all notes, for yearly notes only
and for onetime notes only):
```
  /tikz/note font=<code>
  /tikz/note yearly font =<code>
  /tikz/note onetime font =<code>
```
where `<code>` can be e.g. a font changing command. 
Default for `note font` is `\small`, default for `note yearly font` is `\sffamily`.

Example: You would like to change the size of all notes to `\large`. This can be either done by
```
\PrintFantasyCalendarYear[note font=\large]{417}
  {
    if (Birthday) [red]
  }
```
or by 
```
\tikzset{note font=\large} %% Has an effect on all \PrintFantasyCalendarYear afterwards.
\PrintFantasyCalendarYear{417}
  {
    if (Birthday) [red]
  }
```
If you only want to change the size of Birthdays, use 
```
\PrintFantasyCalendarYear{417}
  {
    if (Birthday) [red, note yearly font=\large]
  }
```
