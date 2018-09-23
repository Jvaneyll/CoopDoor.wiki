# Automated coop door

## Introduction
We recently acquired chickens and quite rapidly, opening and closing the door every mornin/night become cumbersome. In addition, when you want to leave your house for a long week-end (when food and water is not limiting) or longer holidays, it's quite difficult to ask your neighboors and friends come twice a day at the right time to perform that relatively simple task. But still you want the beloved children's chickens to be protected from nocturnal predators around...
There came the motivation : why not to make a simple and cheap (at least cheaper than commercial solutions) automated coop door ?

## Technical choices
### Mobile parts
To keep it simple, I wanted to have a simple DC motor to open and close a horizontally sliding door as there was not enough space to make vertical move on our coop. I quickly opted for a direct rack and pinion transmission on the superior edge of the door.
Parts used and link to providers
- [reducted 12V DC motor](https://www.conrad.com/ce/en/product/222367/)
- [rack Reely in Polyacetal](https://www.conrad.com/ce/en/product/1515294/)
- [Gear/Pinion](https://www.conrad.com/ce/en/product/231762/)

### Controller systems
Again, opting for simplicity but reliability, I thought using an a small as possible controller to drive an H-bridge controlling the motor in both direction. In order to decide the times for opening/closing the door, I decided to opt on a Real Time Controller (RTC) and calculate the sunrise and sunset based on the current date/time of the year/day.
### Power supply
As the coop is not close to a plug, and not willing to recharge batteries manually, I decided to opt for a totally autonomous "off the grid" system using solar panel and lead battery.

