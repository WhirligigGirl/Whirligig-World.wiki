Whirligig World contains four patches for [Kronometer](https://github.com/StollD/Kronometer) to add a custom clock system to the game's timer and date displays, with four variants.

The Kronometer Mode can be switched in the file GameData/WhirligigWorld/Settings.cfg

# MesbinKerbin (Kerbalized Mesbin Time)

*This is the default mode and is most like the 6-hour stock clock. Its relationship with the astronomical mesbin day is more tenuous than the classic version, and the second length is a little too long compared to the earth-second, but it preserves the number of seconds per day.*

The fundamental unit of time, equivalent to the day, is the **FORTNIGHT**. There are 14 Mesbin Rotation Periods per fortnight. The fortnight is divided into 6 **HOURS**, which is divided into 60 **MINUTES**, and then again into 60 **SECONDS**

There are 563.894804 fortnights in an **ORBIT**, which is the 155 earth-day-long sidereal orbital period of Mesbin.

If the year ends halfway through a day, the clock will go:  
Orbit 1 fortnights 563 ==> Orbit 2 fortnights 0 (Instead of starting directly with Day 1).  
Day 0 will last until fortnights 563 would have ended, then fortnights 1 will start.

So in short: 564 fortnights per orbit. 6 hours per fortnight. 60 minutes per hour. 60 seconds per minute.  
Or in real time:
* Second: 1.0125 seconds
* Minute: 66.15 seconds
* Hour: 3969 seconds
* Fortnight: 23814 seconds
* Orbit: 13428590.860414151 seconds

The Calendar has eight "months," or Dermonths, with either 71 or 70 fortnights, alternating back and forth. The first month has 71 fortnights. Each month is approximately equal to the sidereal orbital period of Derbin.
* Mesmonth
* Statmonth
* Thresomonth
* Graymonth
* Troymonth
* Kerbmonth
* Derminmonth
* Dermonth

# MesbinEarth (Greenwich Mesbin Time)

*This mode is most like the real world clock and is most intuitive for real world timing. Its relationship with the astronomical Mesbin day is more tenuous than the classic version, and the second length is a little too short compared to the earth-second, but it preserves the number of seconds per day.*

The fundamental unit of time, equivalent to the day, is the **FIFTYNIGHT**, abbreviated with the roman numeral **L** (and sometimes just called "Fiddy"). There are 50 Mesbin-rotation-periods within each fiftynight. The Fiftynight is divided into 24 **HOURS**, which is divided into 60 **MINUTES**, which is divided into 60 **SECONDS**. There are 157.890545 Fiftynights in a Mesbin-**ORBIT**. (The sidereal orbital period of Mesbin)

If the year ends halfway through a day, the clock will go:  
Orbit 1 Fiftynight 157 ==> Orbit 2 Fiftynight 0 (Instead of starting directly with Fiftynight 1).  
Fiftynight 0 will last until Fiftynight 157 would have ended, then Fiftynight 1 will start.

So in short: 158 Fiftynights per Orbit. 24 Hours per Fiftynight. 60 Minutes per Hour. 60 Seconds per Minute.  
Or in real time: 
* Second: 0.984375 seconds
* Minute: 59.0625 seconds
* Hour: 3543.75 seconds
* Fiftynight: 85050 seconds
* Orbit: 13428590.860414151 seconds.

There are eight months or "Dermonths," each about equal to the sidereal orbital period of Derbin. They either have 20 or 19 Fiftynights
* Unicemder: 20
* Bicemder: 19
* Tricemder: 20
* Quademder: 19
* Quintemder: 20
* Hexemder: 19
* Septemder: 20
* Octoder: 20

# MesbinClassic (Mesbin Astronomical Clock)

*This is the original classic clock. It is great in-universe because it is tied to the day of Mesbin. But its flawed in that the only way to get the smallest unit to equal a second was the have a nonstandard division of the hour.*

The fundamental unit of time, equivalent to the hour, is the **DAY**, the sidereal day of Mesbin, which is equal to exactly 1701 earth seconds or about 28 earth minutes. Each day is divided into 40 equal **MOMENTS**, and each moment is divided into 40 equal (mesbin-)**SECONDS**. One mesbin-second is equal to 1.063125 earth-seconds.

There are 14 **FORTNIGHTS** in a day. That's 6.615 earth/kerbin-Hours. So the equivalent of the "day" length, is not the actual mesbin day, but the fortnight. There are 563.894804 fortnights in an **ORBIT**, which is the 155 earth-day-long sidereal orbital period of Mesbin.

At the end of the year, there is a short Fortnight which is only 5.9 hours long. Instead of cutting off the day and beginning a new one early, the new year will begin early and it will be Day 0 (instead of Day 1)

If the year ends halfway through a day, the clock will go:  
Orbit 1 Fortnight 563 ==> Orbit 2 Fortnight 0 (Instead of starting directly with Day 1).  
Fortnight 0 will last until Fortnight 563 would have ended, then Fortnight 1 will start.

So in short: 564 fortnights per orbit. 14 days per fortnight. 40 moments per day. 40 seconds per moment.   
Or in real time:
* Second: 1.063125 seconds.
* Moment: 42.525 seconds.
* Day: 1701 seconds.
* Fortnight: 23814 seconds.
* Orbit: 13428590.860414151 seconds.

The Calendar has eight "months," or Dermonths, with either 71 or 70 fortnights, alternating back and forth. The first month has 71 fortnights. Each month is approximately equal to the sidereal orbital period of Derbin.
* Mesmonth
* Statmonth
* Thresomonth
* Graymonth
* Troymonth
* Kerbmonth
* Derminmonth
* Dermonth

# Kerbmun 

*Designed to work well for humans and kerbals to understand while living on the surface of Kerbmun, though it's not a bad clock to use if you're on Mesbin.*

The fundamental unit is the (kerbmun-)**DAY** (abbreviated kD). It is equal to the solar rotation period of Kerbmun. There are 30 **HOURS** in a day, which are divided into 60 **MINUTES**, and then further into 60 **SECONDS**. There are 123.184394 Days in a **MesORBIT**, which is the sidereal orbital period of Mesbin and is equivalent to a "year."

At the end of a day, if there is not enough time left in the year to fit another full day, the current year will end as well, and the new day will be the first day of the next year. This will automatically produce leap years. (Though in a way that is somewhat less generally predictable than a setup with predefined leap days)

So in short: 123 Days per Orbit. 30 Hours per Day. 60 Minutes per Hour. 60 Seconds per Minute.  
Or in real time:
* Second: 1.0093714 seconds
* Minute: 60.5622838 seconds
* Hour: 3633.73703 seconds
* kDay: 109012.111 seconds
* mesOrbit: 13428590.860414151 seconds

There are four "months," which are really seasons. Each are 31 kDays long except for the last, which is 30.
* Verne
* Sama
* Autu
* Went
