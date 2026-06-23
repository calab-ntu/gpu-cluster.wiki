# Steps
1. Run test
   1. 
2. Determine the test results

## Node category rules
* `stableq`: 
  * Get `Good` in all burn-in tests in 6 months.
  * Crashed less than 2 times in 6 months.
* `workq`:
  * Get `OK` or better in all burn-in tests in 6 months.
  * Crashed less than 4 times in 6 months.
* `unstableq`:
  * Get `Fail` once or more in burn-in tests in 6 months.
  * Crashed more than 4 times in 6 months.

# Log
> Result definition <br>
> `FAIL` : GAMER crashed in test. <br>
> `OK`   : Finish simulation.(`Data_000005` generated) <br>
> `GOOD` : `Record__Conservation` file same as reference. <br>

## `eureka`
| node name | 2026/06    |
|----------:|-----------:|
| eureka01  | OK; OK     |
| eureka02  | OK; OK     |
| eureka03  | GOOD; GOOD |
| eureka04  | OK; OK     |
| eureka05  | OK; OK     |
| eureka06  | OK; OK     |
| eureka07  | OK; OK     |
| eureka08  | OK; OK     |
| eureka09  | OK; OK     |
| eureka10  | OK; OK     |
| eureka11  | OK; OK     |
| eureka12  | OK; OK     |
| eureka13  | OK; OK     |
| eureka14  | OK; OK     |
| eureka15  | OK; OK     |
| eureka16  | OK; OK     |
| eureka17  | Fail; OK; Down:1 |
| eureka18  | OK; OK     |
| eureka19  | OK; OK     |
| eureka20  | OK; OK     |
| eureka21  | OK; OK     |
| eureka22  | OK; OK     |
| eureka23  | OK; OK     |
| eureka24  | OK; OK     |
| eureka25  | OK; OK Down:1 |
| eureka26  | OK; OK     |
| eureka27  | OK; OK     |
| eureka28  |         |
| eureka29  | OK; OK     |
| eureka30  | OK; OK     |
| eureka31  | GOOD; GOOD |
| eureka32  | FAIL; FAIL<br> (cuda arch not compatible) |
| eureka33  | FAIL; FAIL<br> (cuda arch not compatible) |

## `spock`
| node name | 2026/06    |
|----------:|-----------:|
| spock01   | GOOD; GOOD |
| spock02   | GOOD; GOOD |
| spock03   | GOOD; GOOD; DOWN:1 |
| spock04   | OK; OK     |
| spock05   | GOOD; GOOD |
| spock06   | GOOD; GOOD |
| spock07   | GOOD; GOOD |
| spock08   | GOOD; GOOD |
| spock09   | GOOD; GOOD |
| spock10   | GOOD; GOOD |
| spock11   | GOOD; GOOD |
| spock12   | GOOD; GOOD |
| spock13   | GOOD; GOOD |
| spock14   | GOOD; GOOD |
| spock15   | GOOD; GOOD |
| spock16   | GOOD; GOOD |
| spock17   | GOOD; GOOD |
| spock18   | GOOD; GOOD |
| spock19   | GOOD; GOOD |
| spock20   | GOOD; GOOD |
| spock21   | GOOD; GOOD |
| spock22   | GOOD; GOOD |
| spock23   | GOOD; GOOD |
| spock24   | GOOD; GOOD |
| spock25   | OK; OK     |
| spock26   | Fail; Fail<br> (cuda arch not compatible) |
| spock27   | GOOD; GOOD |
| spock28   | GOOD; GOOD |
