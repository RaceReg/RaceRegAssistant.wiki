# LIF files

### LIF files contain the results of a (FinishLynx) timing system. It can be created using the .evt file and the results from the timing system.

---

This documentation contains the information to understand and use LIF files. The purpose of this wiki in the RaceRegAssistant project is the purpose to convert [EagleEye](https://www.eagleeyedv.com/) timing system LIF file results into a FinishLynx accepted LIF file that can be more widely accepted by various Meet Management software packages (like [RunnerCard](https://runnercard.com)). This should also help in the future for a general help to view and get data from timing systems to meet management software packages in general.

---

## Line 1
The first line in a LIF file contains the information of the event, round and heat in which the timing results are recorded. Below is the format for the first line (obtained from [here](http://www.finishlynx.com/2017/01/file-formats-meet-manager/) and [here](http://www.finishlynx.com/download/finishlynx-documentation/finishlynx-manuals/finishlynx_version_4.pdf)). 

Event Number | Round Number | Heat Number | Event Name | Wind | Wind Units | Template File | ? | ? | Distance (meters) | Start Time (HR:MN:SEC.SEC)

(_Each bar_ '|' _represents a comma_)
Note: Some items are not currently known and will be updated when possible.

- Event Number: Event number assinged by Meet Management software. Also found in [.evt](https://github.com/RaceReg/RaceRegAssistant/wiki/EVT-File) file.
- Round Number:
- Heat Number:
- Event Name:
- Wind:
- Wind Units:
- Template File:
- ?
- ?
- Distance: 
- Start Time: 

## Following lines:
The following lines in the LIF file following the following format (each time entry is seperated by a line).

Place | ID | Lane | Last Name | First Name | Affiliation | Time | License | Delta Time | ReacTime | Splits | Time Trial Start Time | User 1 | User 2 | User 3

(_Each bar_ '|' _represents a comma_)