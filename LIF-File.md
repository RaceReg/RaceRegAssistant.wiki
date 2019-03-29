# LIF files

### LIF files contain the results of a (FinishLynx) timing system. It can be created using the .evt file and the results from the timing system.

---

This documentation contains the information to understand and use LIF files. The purpose of this wiki in the RaceRegAssistant project is the purpose to convert [EagleEye](https://www.eagleeyedv.com/) timing system LIF file results into a FinishLynx accepted LIF file that can be more widely accepted by various Meet Management software packages (like [RunnerCard](https://runnercard.com)). This should also help in the future for a general help to view and get data from timing systems to meet management software packages in general.

---

## Line 1
The first line in a LIF file contains the information of the event, round and heat in which the timing results are recorded. Below is the format for the first line (obtained from [here](http://www.finishlynx.com/2017/01/file-formats-meet-manager/) and [here](http://www.finishlynx.com/download/finishlynx-documentation/finishlynx-manuals/finishlynx_version_4.pdf)). 

Event Number | Round Number | Heat Number | Event Name | Wind | Wind Units | Template File | ? | ? | Distance | Start Time 

(_Each bar_ '|' _represents a comma_)

Note: Some items are not currently known and will be updated when possible.

- Event Number: Event number assigned by Meet Management software. Also found in [.evt](https://github.com/RaceReg/RaceRegAssistant/wiki/EVT-File) file. Each event has a unique ID.
- Round Number: Round number assigned by Meet Managment software. Also found in [.evt](https://github.com/RaceReg/RaceRegAssistant/wiki/EVT-File) file. Imagine timed trials vs. finals.
- Heat Number: Heat number assigned to the round for this event assigned by Meet Managment software. Also found in [.evt](https://github.com/RaceReg/RaceRegAssistant/wiki/EVT-File) file. 
- Event Name: Name of the the event, created in Meet Management software. Also found in [.evt](https://github.com/RaceReg/RaceRegAssistant/wiki/EVT-File) file. 
- Wind: Value of wind speed.
- Wind Units: Units that wind speed is captured in.
- Template File: Unknown. If you know the information, [email us](mailto:contact@racereg.run).
- ? : Unknown. If you know the information, [email us](mailto:contact@racereg.run).
- ? : Unknown. If you know the information, [email us](mailto:contact@racereg.run).
- Distance: Distance of the event (known to be in meters). Please [email us](mailto:contact@racereg.run) if you have more information.
- Start Time: Start time of the race. Format (HR:MN:SEC.SEC)

## Following lines:
The following lines in the LIF file following the following format (each time entry is seperated by a line).

Place | ID | Lane | Last Name | First Name | Affiliation | Time | License | Delta Time | ReacTime | Splits | Time Trial Start Time | User 1 | User 2 | User 3

(_Each bar_ '|' _represents a comma_)

Note: Some items are not currently known and will be updated when possible.

- Place: Place of the participant in finishing the race.
- ID: ID of the Racer, assigned by Meet Managment software (could be a bib number). Can be found in the [.evt](https://github.com/RaceReg/RaceRegAssistant/wiki/EVT-File) file.
- Lane: Lane that the participant particiapted in. If on a track, it could be lane on the track. If not on track or a long distance race, it is "imaginary" lane for each participant.
- Last Name: Last name of participant. Needs to match value from [.evt](https://github.com/RaceReg/RaceRegAssistant/wiki/EVT-File) file.
- First Name: First name of participant. Needs to match value from [.evt](https://github.com/RaceReg/RaceRegAssistant/wiki/EVT-File) file.
- Affiliation: Afiiliation of the participant. Needs to match value from [.evt](https://github.com/RaceReg/RaceRegAssistant/wiki/EVT-File) file.
- Time: Finish time of the participant. Format: (HR:MN:SEC.SEC)
- License: Type of identification from a licensing authority. Please [email us](mailto:contact@racereg.run) if you have more information.
- Delta Time: Time difference from last racer to current racer. Racer in first place will have their finish time value here. Format: (HR:MN:SEC.SEC)
- ReacTime: Reaction time from ReacTime Championship software.
- Splits: Splits of participant. Please [email us](mailto:contact@racereg.run) if you have more information.
- Time Trial Start Time:  Unknown. If you know the information, [email us](mailto:contact@racereg.run).
- User 1:  Unknown. If you know the information, [email us](mailto:contact@racereg.run).
- User 2:  Unknown. If you know the information, [email us](mailto:contact@racereg.run).
- User 3:  Unknown. If you know the information, [email us](mailto:contact@racereg.run).

---