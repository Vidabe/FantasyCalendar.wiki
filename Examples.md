# Gregorian Calendar
You can simulate our real world calendar. This may be useful to add birthdays or other occasions.
Please note that year below "1" are not working as expected.
```
% !TEX encoding = UTF-8 Unicode
\documentclass[paper=landscape]{scrartcl}

\usepackage{color}
\typearea{30}
\usepackage{multicol}

\input fantasycalender.code.tex


\FantasyCalendarAddMonths{6}{
  January=31, 
  February=28, 
  March=31, 
  April=30, 
  May=31, 
  June=30, 
  July=31 , 
  August=31, 
  September=30, 
  October=31 ,
  November=30 ,
  December=31 ,
}

\FantasyCalendarAddDays{Monday, Tuesday, Wednesday, Thursday, Friday, Saturday, Sunday}


\DefineLeapYear
  {
    year divisible by 4;
    but not divisible by 100;
    but divisible by 400;
  }
  { February=+1 }

\FantasyCalendarDateEntry{1-1}{New Year}
\FantasyCalendarDateEntry{12-31}{Silvester}

\FantasyCalendarDateEntry{6-23}[Birthday]{A Birthday}
\FantasyCalendarDateEntry{2-12}[Birthday]{Another Birthday}
\FantasyCalendarDateEntry{8-5}[Birthday]{The Birthday}


\begin{document}
\centering
\PrintFantasyCalendarYear{\the\year}
  {
    if (Birthday) [red, note yearly font=\large]   
    if (Saturday,Sunday) [blue]   
  }
\end{document}
```

# https://tex.stackexchange.com/questions/170462/calendar-in-latex
Here is my take on the calendar shown in https://tex.stackexchange.com/questions/170462/calendar-in-latex:
```
% !TEX encoding = UTF-8 Unicode
\documentclass[paper=landscape]{scrartcl}

\usepackage[margin=1cm]{geometry}
\usepackage{l3benchmark}
\usepackage{calc}

\input{fantasycalender.code}
\usetikzlibrary{calc}
\FantasyCalendarAddMonths{6}{
  January=31, 
  February=28, 
  March=31, 
  April=30, 
  May=31, 
  June=30, 
  July=31 , 
  August=31, 
  September=30, 
  October=31 ,
  November=30 ,
  December=31 ,
}

\FantasyCalendarAddDays{Monday, Tuesday, Wednesday, Thursday, Friday, Saturday, Sunday}


\DefineLeapYear
  {
    year divisible by 4;
    but not divisible by 100;
    but divisible by 400;
  }
  { February=+1 }


%% https://tex.stackexchange.com/questions/170462/calendar-in-latex
%% Based on https://texample.net/tikz/examples/birthday-calendar/
%% by Hakon Malmedal

\tikzset
  {%
    execute after box scope=%
      {%
        \draw (today-box.south east) node [anchor=south east] {\Huge\%d-};%
      }%
  }%

\pgfkeys{/tikz/flag-flying day/.code =
  {%
    \tikzset%
      {%
        execute after box scope=%
          {\draw(today-box.south west) node [anchor=south west] {\usebox{\flagNO}};}
      }%
  }%
}


\definecolor{roed}{rgb}{0.937254901961,0.16862745098,0.176470588235}
\definecolor{blaa}{rgb}{0,0.156862745098,0.407843137255}

\newsavebox{\flagNO}
\savebox{\flagNO}{%
\begin{tikzpicture}%
  \fill[roed] rectangle (6pt,6pt);
  \fill[roed,yshift=10pt] rectangle (6pt,6pt);
  \fill[roed,xshift=10pt] rectangle (12pt,6pt);
  \fill[roed,xshift=10pt,yshift=10pt] rectangle (12pt,6pt);
  \fill[blaa,yshift=7pt] rectangle (22pt,2pt);
  \fill[blaa,xshift=7pt] rectangle (2pt,16pt);
\end{tikzpicture}%
}



\FantasyCalendarDateEntry{01-01}[Flag-Day]{Første nyttårsdag}
\FantasyCalendarDateEntry{01-21}[Flag-Day]{Prinsesse Ingrid Alexandra}
\FantasyCalendarDateEntry{02-06}[Flag-Day]{Samefolkets dag}
\FantasyCalendarDateEntry{02-21}[Flag-Day]{Kong Harald~V}
\FantasyCalendarDateEntry{05-01}[Flag-Day]{Offentlig høytidsdag}
\FantasyCalendarDateEntry{05-08}[Flag-Day]{Frigjøringsdagen}
\FantasyCalendarDateEntry{05-17}[Flag-Day]{Grunnlovsdag}
\FantasyCalendarDateEntry{06-07}[Flag-Day]{Unionsoppløsningen}
\FantasyCalendarDateEntry{06-23}{Sankthansaften}
\FantasyCalendarDateEntry{07-04}[Flag-Day]{Dronning Sonja}
\FantasyCalendarDateEntry{07-20}[Flag-Day]{Kronprins Haakon}
\FantasyCalendarDateEntry{07-29}[Flag-Day]{Olsok}
\FantasyCalendarDateEntry{08-19}[Flag-Day]{Kronprinsesse Mette-Marit}
\FantasyCalendarDateEntry{10-24}{FN-dagen}
\FantasyCalendarDateEntry{12-25}[Flag-Day]{Første juledag}
\FantasyCalendarDateEntry{12-26}{Andre juledag}

\FantasyCalendarDateEntry{05-07}{Brahms [1833]}

\FantasyCalendarSpecialEntry{Easter}{Første påskedag}
\FantasyCalendarSpecialEntry{Easter=-49}{Fastelavnssøndag}
\FantasyCalendarSpecialEntry{Easter=-7}{Palmesøndag}
\FantasyCalendarSpecialEntry{Easter=-3}{Skjærtorsdag}
\FantasyCalendarSpecialEntry{Easter=-2}{Langfredag}
\FantasyCalendarSpecialEntry{Easter=+1}{Andre påskedag}
\FantasyCalendarSpecialEntry{Easter=+39}{Kristi himmelfartsdag}
\FantasyCalendarSpecialEntry{Easter=+49}{Første pinsedag}
\FantasyCalendarSpecialEntry{Easter=+50}{Andre pinsedag}

\FantasyCalendarSpecialEntry{Advent}{Advent}
%\FantasyCalendarSpecialEntry{Advent=+7}{2.\ Advent}
%\FantasyCalendarSpecialEntry{Advent=+14}{3.\ Advent}
%\FantasyCalendarSpecialEntry{Advent=+21}{4.\ Advent}



\begin{document}

\PrintFantasyCalendarYear
  [
    , day text = {}
    , note font = {\color{black}}
    , box outer sep = 5pt
    , box = { rounded corners }
    , phantom days
  ]
  {\the\year}
  {
  if (Sunday,
      Easter=-3, % Maundy Thursday
      Easter=-2, % Good Friday
      Easter,    % Easter Sunday
      Easter=1,  % Easter Monday
      Easter=39, % Feast of the Ascension
      Easter=49, % Pentecost
      Easter=50, % Whit Monday
      equals=01-01,
      equals=05-01,
      equals=05-17,
      equals=12-25,
      equals=12-26) [red]
  if (Flag-Day,
      Easter,
      Easter=49
      ) [flag-flying day]
  }
\end{document}
```

# DnD5e 
```
% !TEX encoding = UTF-8 Unicode
\documentclass[paper=landscape]{scrartcl}

\usepackage[margin=1cm]{geometry}
\usepackage{color}

\input fantasycalender.code.tex

%% Dungeon Masters Guide, p.33
%% Offset chosen by me
\FantasyCalendarAddMonths{4}{
  Hammer=31, 
  Alturiak=30, 
  Ches=30, 
  Tarsakh=31, 
  Mirtul=30, 
  Kythorn=30, 
  Flamerule=31 , 
  Eleasis=30, 
  Eleint=31, 
  Marpenoth=30 ,
  Uktar=31 ,
  Nightal=30 ,
}

\FantasyCalendarAddDays
  {
    first-day,
    second-day,
    third-day,
    fourth-day,
    fifth-day,
    sixth-day,
    seventh-day,
    eight-day,
    ninth-day,
    tenth-day
  }


\DefineLeapYear
  {
    year divisible by 4;
  }
  { Hammer=+1 }



\FantasyCalendarDateEntry{1-31}{Midwinter}
\FantasyCalendarDateEntry{1-32}{Shieldmeet}
\FantasyCalendarDateEntry{4-31}{Greengrass}
\FantasyCalendarDateEntry{7-31}{Midsummer}
\FantasyCalendarDateEntry{9-31}{Highharvestide}
\FantasyCalendarDateEntry{11-31}{The Feast of the Moon}


\begin{document}
\PrintFantasyCalendarYear {200} {}
\end{document}
```

# Klingon
```
% !TEX encoding = UTF-8 Unicode
\documentclass[paper=landscape]{scrartcl}

\usepackage{color}
\typearea{30}

\input fantasycalender.code.tex


%% https://startreklitverse.com/klingon-calendar.php
%% https://startreklitverse.com/klingon-calendar-introduction.php
\FantasyCalendarAddMonths{0}{
  Jo'vos=48, 
  Soo'jen=48, 
  Lo'Bral=48, 
  Maktag=48, 
  Merruthj=48, 
  Doqath=48, 
  Xan'lahr=48 , 
  Nay'Poq=48, 
  A'Kahless=48, 
}


% http://klingon.wiki/En/Weekdays
\FantasyCalendarAddDays{DaSjaj, povjaj, ghItlhjaj, loghjaj, buqjaj, ghInjaj, lojmItjaj, jaj wa'}


\ExplSyntaxOn

\tl_set:Nn \l__fantasycalendar_text_month_tl 
  {
    \bfseries
    Dim \space \l_fantasycalendar_current_year_tl
    \space -- \space
    \%mt \space [\%m0]
}


\ExplSyntaxOff


\begin{document}

\PrintFantasyCalendarYear{2591} { }

\end{document}
```

# 40K
```
% !TEX encoding = UTF-8 Unicode
\documentclass[paper=landscape]{scrartcl}

% Not quite elegant, but it works
%
% Source:
% https://warhammer40k.fandom.com/wiki/Imperial_Dating_System


\usepackage[margin=1cm]{geometry}
\usepackage{color}

\input fantasycalender.code.tex

\FantasyCalendarAddMonths{6}{
  January=31, 
  February=28, 
  March=31, 
  April=30, 
  May=31, 
  June=30, 
  July=31 , 
  August=31, 
  September=30, 
  October=31 ,
  November=30 ,
  December=31 ,
}

\FantasyCalendarAddDays{Monday, Tuesday, Wednesday, Thursday, Friday, Saturday, Sunday}


\DefineLeapYear
  {
    year divisible by 4;
    but not divisible by 100;
    but divisible by 400;
  }
  { February=+1 }



\ExplSyntaxOn

\fp_const:Nn \c__imperial_calendar_makr_nr_fp { 1000/(366*24) }

\cs_new:Npn \GetCorrectYear #1
  {
    \int_set:Nn \l_tmpa_int { \int_div_truncate:nn {#1} { 1000 } }
    \int_set:Nn \l_tmpb_int { #1 - \l_tmpa_int*1000 }
    \bfcalnumbertominimumdigits \l_tmpb_int { 3 }
    .
    M \int_eval:n { \l_tmpa_int + 1 }
  }
    
\cs_new:Npn \GetCorrectFraction #1 #2
  {
    \int_set:Nn \l_tmpa_int 
      { 
        \fp_eval:n { floor ( ( (#1) * 24 + #2)*\c__imperial_calendar_makr_nr_fp )  }
      }
    \bfcalnumbertominimumdigits \l_tmpa_int { 3 }
  }


\tikzset
  {
    day ~ text=
      {
        \%d0 \\
        0
        .
        \GetCorrectFraction { \%s0 - 1 } { 0 }
        .
        \GetCorrectYear{ \%y0 }
      }
  }
\ExplSyntaxOff


\begin{document}


\centering
\PrintFantasyCalendarYear[]{\the\year}
  {
%    
  }

\PrintFantasyCalendarYear[]{40000}
  {
%    
  }

  
\end{document}
```

# Fantasy

```
% !TEX encoding = UTF-8 Unicode
\documentclass[paper=landscape]{scrartcl}

\usepackage{color}
\typearea{30}
\usepackage{multicol}

\input fantasycalender.code.tex

\FantasyCalendarAddMonths{2}{
  Basoth=40, 
  Eganar=45, 
  Dumena=40, 
  Sapara=40, 
  Paraduk=45, 
  Siduk=45, 
  Mushera=40 , 
  Eskian=40, 
  Zianna=45, 
  Ribrun=40 ,
}

\FantasyCalendarAddDays{Sielan, Flethan, Wanuran, Usyn, Jundal, Izach, Verhan, Haturan,Agguan}

\NewFantasyMoon \Eria { 42 } { 21 }
\NewFantasyMoon \Surios { 17 } { 9 }

\DefineLeapYear
  {
    year divisible by 19;
    but not divisible by 152;
  }
  { Ribrun=+3 }



\FantasyCalendarDateEntry{1-1}{New Year}
\FantasyCalendarOneTimeEntry{417-1-20}{Start of campaign}
\FantasyCalendarOneTimeEntry{417-1-20}{Hero died to Goblin}
\FantasyCalendarOneTimeEntry{417-1-21}{NewHero arrived}
\FantasyCalendarDateEntry{2-43}{Be thankful of still being alive}

\FantasyCalendarSpecialEntry{all-moons=full}{THE APOCALYPSE!}
\FantasyCalendarSpecialEntry{all-moons=new}{THE APOCALYPSE TOO!}


\begin{document}

\begin{multicols}{2}


Moons overlapping new-moon
\begin{itemize}
\CompareMoons { \Surios , \Eria } { new-moon } { iso=417-1-1, nr-of-entries=10 } 
  {
    \item \Surios{\%{ordinal}} \Eria{\%{ordinal}} \%{iso} 
 }
 \end{itemize}
 
Moons overlapping full-moon 
\begin{itemize}
\CompareMoons { \Surios , \Eria } { full-moon } { iso=417-1-1, nr-of-entries=10 } 
  {
    \item \Surios{\%{ordinal}} \Eria{\%{ordinal}} \%{iso} 
 }
 \end{itemize}
 
\end{multicols}

\newpage

\PrintFantasyCalendarYear{417}
  {
%    if (all-moons=full) [red]
%    if (all-moons=new) [red]
  }
\end{document}
```