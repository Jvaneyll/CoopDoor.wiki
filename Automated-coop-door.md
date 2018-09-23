# Automated coop door

## Introduction
We recently acquired chickens and quite rapidly, opening and closing the door every mornin/night become cumbersome. In addition, when you want to leave your house for a long week-end (when food and water is not limiting) or longer holidays, it's quite difficult to ask your neighboors and friends come twice a day at the right time to perform that relatively simple task. But still you want the beloved children's chickens to be protected from nocturnal predators around...
There came the motivation : why not to make a simple and cheap (at least cheaper than commercial solutions) automated coop door ?

## Technical choices
### Mobile parts
To keep it simple, I wanted to have a simple DC motor to open and close a horizontally sliding door as there was not enough space to make vertical move on our coop. I quickly opted for a direct rack and pinion transmission on the superior edge of the door.
**Parts used and link to providers**
- [reducted 12V DC motor](https://www.conrad.com/ce/en/product/222367/)
- [rack Reely in Polyacetal](https://www.conrad.com/ce/en/product/1515294/)
- [Gear/Pinion](https://www.conrad.com/ce/en/product/231762/)

### Controller systems
Again, opting for simplicity but reliability, I thought using an a small as possible controller to drive an H-bridge controlling the motor in both direction. In order to decide the times for opening/closing the door, I decided to opt on a Real Time Controller (RTC) and calculate the sunrise and sunset based on the current date/time of the year/day.
**Parts used and link to providers**
- [microcontroller Trinket M0 working with CircuitPython](https://shop.mchobby.be/trinket-metro/1356-trinket-m0-33v-mini-microcontroleur-arduino-ide-et-circuitpython-3232100013568-adafruit.html)
- [Real Time clock or RTC](https://shop.mchobby.be/pi-extensions/1148-pirtc-pcf8523-real-time-clock-for-raspberry-pi-3232100011489-adafruit.html)
- [L298 H bridge](https://shop.mchobby.be/breakout/75-breakout-l298-double-pont-h--3232100000759.html) for signal amplification and 2-ways motor control
### Power supply
As the coop is not close to a plug, and not willing to recharge batteries manually, I decided to opt for a totally autonomous "off the grid" system using solar panel and lead battery.
**Parts used and link to providers**
- [Step-down voltage regulator](https://shop.mchobby.be/regulateurs/465-regul-9v-600ma-step-down-d24v6f9-3232100004658-pololu.html)
- [12V Lead battery](https://www.amazon.com/gp/product/B000V3QT42/)
- [10W solar panel](https://www.mantec.be/en/cellules-solaires/46549-polycrystalline-solar-panel-10-w-12-v-5410329670726.html?search_query=SOL10P&results=1)
- [PWM solar charge regulator](https://www.mantec.be/en/regulateur-solaire/46551-pwm-solar-charge-controller-with-usb-output--10-a-5410329671495.html)

