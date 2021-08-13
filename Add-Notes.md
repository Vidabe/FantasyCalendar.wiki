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


