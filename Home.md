# Frequently Asked Questions

This is a supplemental FAQ to ssdpmEnabler and using 3rd-party NVMe SSDs in Mac laptops.

### 1. How to reduce battery drain during sleep?

When your Mac laptops sleep, unfortunately 3rd-party NVMe SSDs are not put to sleep holding back the whole machines from entering very low-power sleep mode. The workaround is to enter Hibernation (which Apple calls it 'Standby' mode) early, cutting off almost all components from power rails. So the idea is to enter Hibernation/Standby early after sleep long enough to preserve maximum power.

Tuning 'sleep long enough' is quite personal, a trade off of power consumptions, convenience and SSD wear & tear. It depends on individual usage. For example, I assume a book author will spend more time pondering in front of his laptop at idle. Perhaps after 25mins, he/she decides 'Oh sheet. That's it for this writing session. I need a chill.'

How often you enter Hibernation/Standby also determines how frequently the full contents of RAM are written to the SSD. You want to avoid unnecessary wear & tear even though today's SSDs come with good enough endurance for most users.

Hence, finding a right delay is a simple min-max problem. I wouldn't worry much if your pick is sub-optimal. Anything between 20mins and 60mins should be fine and work well. Personally we use (if I recall correctly):

````
sudo pmset -a standbydelayhigh 1500
sudo pmset -a standbydelaylow 1500
````

1500 in seconds means 25mins. The above two lines tell your Mac to enter Hibernation/Standby after sleeping for 25mins regardless of levels of remaining battery charge. This results in near 0-pct battery drain during overnight sleep.
