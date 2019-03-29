# EagleEye to RunnerCard LIF
This file contains information on RunnerCard LIF file and the conversion that will be required to make EagleEye LIF files work with the expected output for RunnerCard Track and Field.

### What EagleEye timing is producing for a LIF file based on the RunnerCard Track and Field produced [.evt](https://github.com/RaceReg/RaceRegAssistant/wiki/EVT-File) file.


```
EventNum,RoundNum,HeatNum,,,
,,Lane,,,,Time,,
,,Lane,,,,Time,,
etc.
```

**Example:**

```
9,1,1,,,
,,1,,,,12.684,,
,,2,,,,11.924,,
,,3,,,,11.549,,
,,4,,,,12.039,,
,,5,,,,11.559,,
,,6,,,,11.684,,
,,7,,,,12.193,,
,,8,,,,11.837,,
```

### Using FinishLynx, this is the type of file that RunnerCard Track and Filed is expecting:

```
EventNum,RoundNum,HeatNum,EventName,WindSpeedValue,WindSpeedUnits,,,,Distance,StartTime (Rounded to 4 decimal places)
Place,0,Lane,LastName,FirstName,Affiliation,Time,,DeltaTime,,,StartTime(Rounded to 3 decimal places),RunnerCardTrackandFieldID,,,DeltaTime,DeltaTime
Place,0,Lane,LastName,FirstName,Affiliation,Time,,DeltaTime,,,StartTime(Rounded to 3 decimal places),RunnerCardTrackandFieldID,,,DeltaTime,DeltaTime
etc.
```

**Example:**
```
7,1,1,Boy's 100 meter   Heat 1 of 3,-1.0,M/S,,,,100,10:15:43.5128
1,0,5,Smith,John,MHS,11.478,,11.478,,,10:15:43.513,8825,,,11.478,11.478
2,0,4,Bird,Joey,NHS,11.648,,0.170,,,10:15:43.513,5181,,,0.170,0.170
3,0,3,Clark,Kenny,SLC,11.819,,0.171,,,10:15:43.513,4381,,,0.171,0.171
4,0,6,Black,Jacob,EHS,12.199,,0.380,,,10:15:43.513,9016,,,0.380,0.380
5,0,2,Payne,Alex,NEWY,12.273,,0.074,,,10:15:43.513,2938,,,0.074,0.074
6,0,7,Johnson,Howard,NCS,12.561,,0.288,,,10:15:43.513,12651,,,0.288,0.288
```

---

This has been the basis of the problem of why I believe RunnerCard Track and Field is _not_ accepting EagleEye LIF files. [RaceRegAssistant](https://github.com/RaceReg/RaceRegAssistant) is going to help with this conversion. In order to understand how we can convert, we also need to look at the [.evt](https://github.com/RaceReg/RaceRegAssistant/wiki/EVT-File) file that RunnerCard Track and Field is generating. Here is the sample of the event/heat for the corresponding to the above example:

**Example:**
```
;Boy's 100 meter 1A -- Heat 1 of 3
7,1,1,"Boy's 100 meter 1A   Heat 1 of 3",,,,,,"100"
,0,2,"Payne","Alex","NEWY",,,,,,,2938,"",""
,0,3,"Clark","Kenny","SLC",,,,,,,4381,"",""
,0,4,"Bird","Joey","NHS",,,,,,,5181,"",""
,0,5,"Smith","John","MHS",,,,,,,8825,"",""
,0,6,"Black","Jacob","EHS",,,,,,,9016,"",""
,0,7,"Johnson","Howard","PIUT",,,,,,,12651,"",""
```

This is the file that we will be able to get data from to fix/adjust the LIF file orginated from EagleEye to be accepted by RunnerCard Track and Field.