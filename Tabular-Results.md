
***
# Introduction <img align="right" width="100" height="100" src="https://github.com/CompEng0001/Mini-HPCC/blob/master/Media/Logos/RubusThicket.bmp">        

Where there is a '£' this is an unknown character, as wpa_passphrase is designed to work for ASCII range 32-95 (inclusive)

## Contents
- [Job Division Alogrithm](#job-division-alogrithm)
- [One Unknown Characters of 8 on 1400MHz processors](#one-unknown-characters-of-8-on-1400mhz-processors)
- [Two Unknown Characters of 8 on 1400MHz processors](#two-unknown-characters-of-8-on-1400mhz-processors)
- [Three Unknown Characters of 8 on 1400MHz processors](#three-unknown-characters-of-8-on-1400mhz-processors)
- [Three Unknown Characters of 8 on 600MHz processors](#three-unknown-characters-of-8-on-600mhz-processors)

## Job Division Algorithm

Character (N) = 95

Split(S) = 1:8

Job Split = round(N/S)

![\Large x=\frac{N\pm\s](https://latex.codecogs.com/gif.latex?J_{S}&space;=&space;\left&space;\lfloor&space;\frac{N}{S}\right&space;\rfloor)




|Core||||Split|||||
|----|----|----|----|----|----|----|----|----|				
||**1**	|**2**	|**3**	|**4**	|**5**	|**6**	|**7**	|**8**|
|**1**	|32-126	|32-79	|32-63	|32-55	|32-50	|32-47	|32-45	|32-43|
|**2**	|	|80-126	|64-94	|56-78	|51-67	|48-62	|46-58	|44-54|
|**3**	|	|	|95-126	|79-102	|68-87	|63-78	|59-72	|55-66|
|**4**	|	|	|	|103-126|88-106	|79-94	|63-86	|67-78|
|**5**	|	|	|	|	|107-126|95-111	|87-101	|79-91|
|**6**	|	|	|	|	|	|112-126|102-114|92-102|
|**7**	|	|	|	|	|	|	|115-126|103-112|
|**8**	|	|	|	|	|	|	|       |113-126|



Interesting results below... 

## One Unknown Character of 8 on 1400MHz processors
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

 <img width="1000" height="300" src="https://github.com/CompEng0001/Mini-HPCC/blob/master/Media/Results/OneUnknownCharactersof8on1400MHzprocessors.PNG">

## Two Unknown Characters of 8 on 1400MHz processors
**Password Supplied:** WHcud6**££** 

**Password Found:** WHcud6**AU**

|Node|Split|Core|Time(s)|Time|Iteration|
|----|-----|----|--------|----------|----------|
|2   |1	   |1	|177.7140|2 Minute(s) 57 Second(s) 714 Millisecond(s) |3222|
|2   |2	   |1	|191.3030|3 Minute(s) 11 Second(s) 303 Millisecond(s)|3222|
|2   |3	   |2	|9.6240  |9 Second(s) 624 Millisecond(s)|150|
|2   |4	   |2	|67.7120 |1 Minute(s) 7 Second(s) 712 Millisecond(s)|918|
|2   |5	   |2	|105.9040|1 Minute(s) 45 Second(s) 903 Millisecond(s)|1398|
|2   |6	   |3	|16.8850 |16 Second(s) 885 Millisecond(s)|246|
|2   |7	   |4	|16.8850 |16 Second(s) 994 Millisecond(s)|246|
|2   |8	   |3	|75.5660 |1 Minute(s) 15 Second(s) 566 Millisecond(s)|1014|

<img width="1000" height="300" src="https://github.com/CompEng0001/Mini-HPCC/blob/master/Media/Results/TwoUnknownCharactersof8on1400MHzprocessors.PNG">

## Three Unknown Characters of 8 on 1400MHz processors
**Password Supplied:** 4FL3p**£££** 

**Password Found:** 4FL3p**7Jr**

|Node|Split|Core|Time(s)|Time|Iteration|
|----|-----|----|-------|------|----------|
|2   |1	   |1	|12269.047|3 Hour(s) 24 Minute(s) 29 Second(s) 47 Millisecond(s)|216083|
|2   |2	   |1	|13185.400|3 Hour(s) 39 Minute(s) 45 Second(s) 4 Millisecond(s)|216083|
|2   |3	   |2	|14113.045|3 Hour(s) 55 Minute(s) 13 Second(s) 45 Millisecond(s)|216083|
|2   |4	   |1	|15087.680|4 Hour(s) 11 Minute(s) 27 Second(s) 680 Millisecond(s)|216083|
|2   |5	   |2	|2862.533 |47 Minute(s) 42 Second(s) 533 Millisecond(s)          |40979|
|2   |6	   |2	|4776.440 |1 Hour(s) 19 Minute(s) 36 Second(s) 440 Millisecond(s)|68627|
|2   |7	   |2	|6047.242 |1 Hour(s) 40 Minute(s) 47 Second(s) 242 Millisecond(s)|87059|
|2   |8	   |3	|287.551  |4 Minute(s) 47 Second(s) 550 Millisecond(s)           |4115|

<img width="1000" height="300" src="https://github.com/CompEng0001/Mini-HPCC/blob/master/Media/Results/ThreeUnknownCharactersof8on1400MHzprocessors.PNG">

## Three Unknown Characters of 8 on 600MHz processors
**Password Supplied:** 4FL3p**£££** 

**Password Found:** 4FL3p**7Jr**

|Node|Split|Core|Time(s)|Time|Iteration|
|----|-----|----|-------|------|----------|
|2   |1	   |1	|25515.214|7 Hour(s) 5 Minute(s) 15 Second(s) 214 Millisecond(s)|216083|
|2   |2	   |1	|27310.411|7 Hour(s) 35 Minute(s) 10 Second(s) 411 Millisecond(s)|216083|
|2   |3	   |2	|29346.950|8 Hour(s) 9 Minute(s) 6 Second(s) 950 Millisecond(s)|216083|
|2   |4	   |1	|31323.084|8 Hour(s) 42 Minute(s) 3 Second(s) 84 Millisecond(s)|216083|
|2   |5	   |2	|5842.193|1 Hour(s) 37 Minute(s) 22 Second(s) 193 Millisecond(s)|40979|
|2   |6	   |2	|9809.431|2 Hour(s) 43 Minute(s) 29 Second(s) 431 Millisecond(s)|68627|
|2   |7	   |2	|12443.619|3 Hour(s) 27 Minute(s) 23 Second(s) 619 Millisecond(s)|87059|
|2   |8	   |3	|586.036|9 Minute(s) 46 Second(s) 36 Millisecond(s)          |4115|

<img width="1000" height="300" src="https://github.com/CompEng0001/Mini-HPCC/blob/master/Media/Results/ThreeUnknownCharactersof8on600MHzprocessors.PNG">