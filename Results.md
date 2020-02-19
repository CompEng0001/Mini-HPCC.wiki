# Introduction <img align="right" width="100" height="100" src="https://github.com/CompEng0001/Mini-HPCC/blob/master/Media/Logos/RubusThicket.bmp">        

Where there is a '£' this is an unknown character, as wpa_passphrase is designed to work for ASCII range 32-95 (inclusive)

Interesting results below... 

## One Unknown Character of 8 on 1.4Ghz processors
**Password Supplied:** zWfrmVY**£** 

**Password Found:** zWfrmVY**A**

|Node|Split|Core|Time(s)|Iteration|
|----|-----|----|-------|----------|
|2   |1	   |1	|1.9970 |34|
|2   |2	   |1	|2.1380	|34|
|2   |3	   |2	|0.2630	|2|
|2   |4	   |2	|0.8270	|10|
|2   |5	   |2	|1.1160	|15|
|2   |6	   |3	|0.3400	|3|
|2   |7	   |4	|0.3040	|3|
|2   |8	   |3	|0.8620	|11|

## Two Unknown Characters of 8 on 1.4Ghz processors
**Password Supplied:** WHcud6**££** 

**Password Found:** WHcud6**AU**

|Node|Split|Core|Time(s)|Iteration|
|----|-----|----|--------|----------|
|2   |1	   |1	|177.7140|3222|
|2   |2	   |1	|191.3030|3222|
|2   |3	   |2	|9.6240  |150|
|2   |4	   |2	|67.7120 |918|
|2   |5	   |2	|105.9040|1398|
|2   |6	   |3	|16.8850 |246|
|2   |7	   |4	|16.8850 |246|
|2   |8	   |3	|75.5660 |1014|


## Three Unknown Characters of 8 on 1.4Ghz processors
**Password Supplied:** 4FL3p**£££** 

**Password Found:** 4FL3p7Jr**7Jr**

|Node|Split|Core|Time(s)|Time|Iteration|
|----|-----|----|-------|------|----------|
|2   |1	   |1	|12269.047|3 Hour(s) 24 Minute(s) 29 Second(s) 47 Millisecond(s)|216083|
|2   |2	   |1	|13185.400|3 Hour(s) 39 Minute(s) 45 Second(s) 4 Millisecond(s)|216083|
|2   |3	   |2	|14113.045|3 Hour(s) 55 Minute(s) 13 Second(s) 45 Millisecond(s)|216083|
|2   |4	   |1	|15087.680|4 Hour(s) 11 Minute(s) 27 Second(s) 680 Millisecond(s)|216083|
|2   |5	   |2	|2862.533 |47 Minute(s) 42 Second(s) 533 Millisecond(s)          |40979|
|2   |6	   |3	|4776.440 |1 Hour(s) 19 Minute(s) 36 Second(s) 440 Millisecond(s)|68627|
|2   |7	   |2	|6047.242 |1 Hour(s) 40 Minute(s) 47 Second(s) 242 Millisecond(s)|87059|
|2   |8	   |3	|287.551  |4 Minute(s) 47 Second(s) 550 Millisecond(s)           |4115|
